# Diário Técnico — Sistema de Monitoramento e Controle de Pressão

## 1. Objetivo

Desenvolver um sistema de monitoramento de pressão diferencial com o sensor MPXV7002DP, utilizando uma placa Heltec ESP32 LoRa V3, com acionamento automático de uma bomba de ar por meio de um módulo relé.

## 2. Componentes utilizados

- Heltec ESP32 LoRa V3.
- Sensor de pressão diferencial MPXV7002DP.
- Módulo relé Keyes SRly.
- Bomba de ar DC.
- Display OLED 128 × 64.
- Resistores de 10 kΩ.
- Protoboard e jumpers.
- Garrafa PET de 2 litros e mangueiras para o experimento.

## 3. Montagem elétrica

- Sensor MPXV7002DP conectado à alimentação de 5 V.
- Saída analógica do sensor conectada ao GPIO 2 por meio de um divisor resistivo.
- Divisor composto por três resistores de 10 kΩ: um antes do GPIO 2 e dois em série entre o GPIO e o GND.
- Módulo relé conectado ao GPIO 4.
- Sensor e relé compartilham a alimentação de 5 V.
- Display OLED conectado pelos GPIOs 17, 18 e 21.

## 4. Desenvolvimento

Inicialmente, foi desenvolvido e validado o monitoramento individual do sensor, com cálculo automático do offset (auto zero), conversão da tensão em pressão e exibição dos resultados no Monitor Serial e OLED.

Posteriormente, o módulo relé foi integrado ao sistema para permitir o controle automático da bomba.

Foi implementada uma lógica de histerese com os seguintes parâmetros:

| Condição de pressão | Ação |
|---|---|
| Abaixo de +1 kPa | Liga a bomba |
| Entre +1 e +2 kPa | Mantém o estado anterior |
| Igual ou superior a +2 kPa | Desliga a bomba |

## 5. Problema encontrado e solução

Durante a integração, o sistema registrava falhas relacionadas aos limites do ADC e à faixa de pressão do sensor.

Essas verificações bloqueavam o funcionamento contínuo do controle automático, impedindo o religamento da bomba após a redução da pressão.

Para identificar o problema, as condições de verificação de falhas foram temporariamente comentadas no código.

Após essa alteração, o controle por histerese passou a funcionar conforme esperado.

**Observação:** as verificações foram desativadas para o experimento, não sendo uma solução definitiva de segurança.

## 6. Resultado obtido

O sistema passou a realizar o monitoramento contínuo da pressão e o acionamento automático da bomba por meio do relé.

O ciclo de funcionamento foi validado:

1. A bomba liga quando a pressão fica abaixo de +1 kPa.
2. A pressão aumenta com a injeção de ar.
3. Ao atingir +2 kPa, a bomba desliga.
4. Com a redução natural da pressão, o sistema aguarda.
5. Quando a pressão fica novamente abaixo de +1 kPa, a bomba liga.

O display OLED permite acompanhar a pressão e o estado do sistema em tempo real.

## 7. Conclusão

A integração entre o sensor MPXV7002DP, a Heltec ESP32 LoRa V3 e o módulo relé foi concluída com sucesso.

O experimento demonstrou a possibilidade de utilizar sensores de pressão, microcontroladores e atuadores para desenvolver um sistema automatizado de monitoramento e controle.

## 8. Imagens

<img src="imagens/01.jpeg" alt="" width="400">
<img src="imagens/02.jpeg" alt="" width="400">
<img src="imagens/03.jpeg" alt="" width="400">

## 12. Código utilizado

<details>
<summary>Ver código C++</summary>

```cpp
#include <Arduino.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

// =========================
// PINOS
// =========================

#define SENSOR_PIN 2
#define RELE_PIN 4

// =========================
// OLED HELTEC V3
// =========================

#define OLED_WIDTH 128
#define OLED_HEIGHT 64

#define OLED_SDA 17
#define OLED_SCL 18
#define OLED_RESET 21

Adafruit_SSD1306 display(
  OLED_WIDTH,
  OLED_HEIGHT,
  &Wire,
  OLED_RESET
);

// =========================
// CONFIGURACOES
// =========================

// Divisor:
// OUT -> 10k -> GPIO2 -> 20k -> GND
const float FATOR_DIVISOR = 1.5;

// Confirmar polaridade do modulo Keyes
const int RELE_ON = HIGH;
const int RELE_OFF = LOW;

// Histerese
const float PRESSAO_LIGAR = 1.0;
const float PRESSAO_DESLIGAR = 2.0;

// Limite de tempo continuo
const unsigned long TEMPO_MAX_BOMBA = 60000;

// Saida fisica desabilitada para validacao
const bool TESTE_SEM_BOMBA = false;

// =========================
// VARIAVEIS
// =========================

float zeroSensor = 0.0;

bool bombaSolicitada = false;
bool falha = false;

unsigned long inicioCiclo = 0;

String motivoFalha = "";

// =========================
// CONTROLE
// =========================

void atualizarRele() {

  // Mantem a bomba fisicamente desligada
  // durante a validacao.
  if (TESTE_SEM_BOMBA || falha) {
    digitalWrite(RELE_PIN, RELE_OFF);
    return;
  }

  digitalWrite(
    RELE_PIN,
    bombaSolicitada ? RELE_ON : RELE_OFF
  );
}

void registrarFalha(const String &motivo) {

  if (falha) return;

  falha = true;
  motivoFalha = motivo;
  bombaSolicitada = false;

  atualizarRele();

  Serial.println();
  Serial.println("FALHA: " + motivoFalha);
  Serial.println("BOMBA DESLIGADA");
}

void solicitarBomba(bool ligar) {

  if (falha) return;

  if (ligar && !bombaSolicitada) {
    inicioCiclo = millis();
  }

  bombaSolicitada = ligar;
  atualizarRele();
}

// =========================
// SETUP
// =========================

void setup() {

  Serial.begin(115200);

  // Estado inicial seguro
  digitalWrite(RELE_PIN, RELE_OFF);
  pinMode(RELE_PIN, OUTPUT);

  atualizarRele();

  analogReadResolution(12);
  analogSetPinAttenuation(
    SENSOR_PIN,
    ADC_11db
  );

  // Alimentacao do OLED
  pinMode(36, OUTPUT);
  digitalWrite(36, LOW);

  delay(100);

  Wire.begin(OLED_SDA, OLED_SCL);

  if (!display.begin(
    SSD1306_SWITCHCAPVCC,
    0x3C
  )) {
    registrarFalha("OLED nao encontrado");

    while (true) {
      atualizarRele();
      delay(1000);
    }
  }

  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.setTextSize(1);
  display.setCursor(0, 0);
  display.println("MPXV7002 + RELE");
  display.println();
  display.println("Iniciando...");
  display.display();

  delay(2000);

  // =========================
  // AUTO ZERO ORIGINAL
  // =========================

  display.clearDisplay();
  display.setCursor(0, 0);
  display.println("AUTO ZERO");
  display.setCursor(0, 15);
  display.println("Deixe P1 e P2");
  display.setCursor(0, 25);
  display.println("abertos.");
  display.setCursor(0, 45);
  display.println("Calculando...");
  display.display();

  long soma = 0;

  for (int i = 0; i < 100; i++) {
    soma += analogRead(SENSOR_PIN);
    delay(100);
  }

  float mediaADC = soma / 100.0;

  float tensaoADC =
    (mediaADC / 4095.0) * 3.3;

  zeroSensor =
    tensaoADC * FATOR_DIVISOR;

  Serial.println();
  Serial.println("AUTO ZERO");

  Serial.print("Zero encontrado: ");
  Serial.print(zeroSensor, 3);
  Serial.println(" V");

  display.clearDisplay();
  display.setCursor(0, 0);
  display.println("AUTO ZERO OK");

  display.setCursor(0, 20);
  display.print("Zero: ");
  display.print(zeroSensor, 3);
  display.println(" V");

  display.display();

  delay(2000);
}

// =========================
// LOOP
// =========================

void loop() {

  // =========================
  // LEITURA ORIGINAL
  // =========================

  int adc = analogRead(SENSOR_PIN);

  float tensaoADC =
    (adc / 4095.0) * 3.3;

  float tensaoSensor =
    tensaoADC * FATOR_DIVISOR;

  float diferencaTensao =
    tensaoSensor - zeroSensor;

  float pressaoKPa =
    diferencaTensao / 1.0;

  // =========================
  // VERIFICACAO DE FALHAS
  // =========================

  // if (!falha) {

  //   if (adc < 20 || adc > 4075) {
  //     registrarFalha("ADC fora do limite");
  //   }

  //   // else if (
  //   //   pressaoKPa < -2.0 ||
  //   //   pressaoKPa > 2.0
  //   // ) {
  //   //   registrarFalha("Pressao fora da faixa");
  //   // }
  // }

  // =========================
  // CONTROLE POR HISTERESE
  // =========================

  if (!falha) {

    if (pressaoKPa >= PRESSAO_DESLIGAR) {

      solicitarBomba(false);

    } else if (pressaoKPa < PRESSAO_LIGAR) {

      solicitarBomba(true);
    }

    // Entre 1 e 2 kPa, mantem estado.

    if (
      bombaSolicitada &&
      millis() - inicioCiclo >= TEMPO_MAX_BOMBA
    ) {
      registrarFalha(
        "Tempo maximo do ciclo excedido"
      );
    }
  }

  atualizarRele();

  // =========================
  // MONITOR SERIAL
  // =========================

  Serial.print("ADC: ");
  Serial.print(adc);

  Serial.print(" | Sensor: ");
  Serial.print(tensaoSensor, 3);

  Serial.print(" V | Pressao: ");
  Serial.print(pressaoKPa, 3);

  Serial.print(" kPa | Comando: ");

  Serial.print(
    bombaSolicitada ? "LIGAR" : "DESLIGAR"
  );

  Serial.print(" | Rele: ");

  Serial.print(
    TESTE_SEM_BOMBA ? "DESABILITADO" :
    (bombaSolicitada && !falha ?
      "ACIONADO" : "DESLIGADO")
  );

  if (falha) {
    Serial.print(" | FALHA: ");
    Serial.print(motivoFalha);
  }

  Serial.println();

  // =========================
  // OLED
  // =========================

  display.clearDisplay();

  display.setTextSize(1);
  display.setCursor(0, 0);
  display.println("MPXV7002 + RELE");

  display.setTextSize(2);
  display.setCursor(0, 18);
  display.print(pressaoKPa, 2);
  display.println(" kPa");

  display.setTextSize(1);
  display.setCursor(0, 44);

  display.print("COMANDO: ");

  if (falha) {
    display.println("FALHA");
  } else {
    display.println(
      bombaSolicitada ? "LIGAR" : "DESLIGAR"
    );
  }

  display.setCursor(0, 56);

  if (falha) {
    display.print("FALHA: VER SERIAL");
  } else if (TESTE_SEM_BOMBA) {
    display.print("RELE DESABILITADO");
  } else {
    display.print(
      bombaSolicitada ? "RELE: LIGADO" : "RELE: DESLIGADO"
    );
  }

  display.display();

  delay(200);
}
```

</details>

---