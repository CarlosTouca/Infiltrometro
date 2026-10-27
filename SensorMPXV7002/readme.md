# MPXV7002DP — Range, Funcionamento e Experimentos

Guia prático baseado no datasheet do MPXV7002DP fornecido, com foco em testes de pressão diferencial usando garrafa, ar comprimido e vácuo.

<img src="imagens/sensor-image.png" alt="Foto do sensor " width="400">

## 1. Range do sensor

A faixa de medição especificada do MPXV7002DP é de **−2 kPa a +2 kPa**. A alimentação nominal é 5 V, com faixa especificada de 4,75 V a 5,25 V. A sensibilidade nominal é aproximadamente 1,0 V/kPa.

**Importante:** ±2 kPa é a faixa de medição. O valor de 75 kPa indicado em *Maximum Ratings* é um limite máximo de pressão para a condição especificada, não uma faixa de medição de 75 kPa. Exceder os limites pode causar dano ou degradação.

## 2. Como a medição diferencial funciona

O sensor compara as pressões aplicadas aos dois lados. Conceitualmente:

```
∆P = P1 − P2
```

Assim, se P1 for maior que P2, a pressão diferencial é positiva; se P1 for menor que P2, é negativa; e se as duas pressões forem iguais, ∆P é aproximadamente zero.

No MPXV7002DP, o datasheet identifica P1 como o lado de pressão e P2 como o lado de vácuo. Para o encapsulamento DP, o lado P1 é identificado pelo lado com a marcação da peça.

<img src="imagens/P1-P2-ID.png" alt="Identificação dos pinos no sensor" width="400">

## 3. Pressão diferencial × tensão de saída

| ∆P | Vout aproximado |
|---|---|
| −2 kPa | 0,5 V |
| −1 kPa | 1,5 V |
| 0 kPa | 2,5 V |
| +1 kPa | 3,5 V |
| +2 kPa | 4,5 V |

Uma aproximação útil, usando os valores nominais, é `∆P ≈ Vout − 2,5` quando a sensibilidade é 1 V/kPa. Na prática, é melhor determinar o offset real do seu sensor por meio de uma medição de zero/calibração.

## 4. Experimento com uma garrafa

Uma garrafa pode funcionar como uma pequena **câmara de pressão**. Uma configuração simples é conectar a garrafa a **P1** e deixar **P2 conectado à atmosfera**. Nesse caso, o sensor mede aproximadamente a diferença entre a pressão dentro da garrafa e a pressão atmosférica.

- **Retirando ar:** a pressão interna cai, portanto ∆P fica negativo e Vout diminui.
- **Colocando ar:** a pressão interna aumenta, portanto ∆P fica positivo e Vout aumenta.

## 5. A bomba de vácuo pode ajudar?

**Sim.** Uma bomba de vácuo é útil para testar a região negativa do sensor, mas deve ser usada com **controle da pressão**. Uma bomba capaz de produzir −20, −50 kPa ou mais pode ultrapassar facilmente a faixa de medição de ±2 kPa.

O ideal é usar uma válvula, regulador ou algum mecanismo de controle para variar a pressão lentamente e trabalhar, por exemplo, em 0, −0,5, −1,0, −1,5 e −2,0 kPa.

## 6. Experimentos recomendados

| Teste | Objetivo |
|---|---|
| P1 e P2 abertos | Encontrar o zero real do sensor. |
| Garrafa com ar | Testar pressão diferencial positiva. |
| Garrafa + bomba de vácuo | Testar pressão diferencial negativa. |
| Inverter P1/P2 | Confirmar que a medição é diferencial e muda de sinal. |
| −2 a +2 kPa controlados | Caracterizar a faixa completa. |
| Registrar ADC × pressão | Obter uma curva de calibração. |

## 7. O teste com o dedo é suficiente?

Ele é suficiente como **teste funcional inicial**: mostra que o sensor responde à pressão e que o sinal está chegando ao microcontrolador. Porém, não é adequado para determinar se o sensor está medindo corretamente em todo o range, porque a pressão aplicada pelo dedo não é conhecida nem controlada.

## 8. Teste positivo e negativo

- Para **pressão positiva**: garrafa → P1 e atmosfera → P2. Aumente a pressão lentamente e observe Vout subindo.
- Para **pressão negativa**: garrafa → P1 e atmosfera → P2. Retire o ar lentamente e observe Vout descendo.
- Para **confirmar a natureza diferencial**: inverta as conexões P1/P2. A mesma diferença física deverá produzir um sinal de sentido oposto.

## 9. Atenção ao ESP32

O sensor trabalha nominalmente com 5 V e pode produzir aproximadamente 4,5 V na saída em +2 kPa. Por isso, não se deve assumir que Vout pode ser ligado diretamente a qualquer entrada ADC do ESP32 sem verificar os limites elétricos da placa e do GPIO utilizado.

Se houver divisor de tensão ou outro condicionamento entre Vout e o ADC, ele deve ser considerado no cálculo de ADC → tensão → pressão.

## 10. Conclusão

O MPXV7002DP é um sensor diferencial com faixa especificada de −2 a +2 kPa. O melhor experimento de bancada é usar uma câmara simples, como uma garrafa, mantendo uma porta como referência atmosférica e variando controladamente a pressão na outra. Uma bomba de vácuo é útil, mas deve ser limitada/regulada para não ultrapassar a faixa de medição nem os limites do componente.

## 10. Links de vídeos experimentais com o sensor

- <https://youtu.be/6n-EFOsbnDw?si=qz8JPkdyPtQJ6E1c> — Usando uma bola de ar para pressionar ar e sugar ar, através de um tubo acoplado ao sensor.
- <https://youtu.be/aQSV56G_U8M?si=YyrIULWekbU7jmpj> — Através de um tubo, inalando e soprando no sensor.
- <https://youtu.be/ExuIzhLLzuY> — Utiliza uma mangueira de nível, eu acho, ligada ao sensor e colocar um pouco de água na outra ponta.


## 11. Imagens do teste inicial


<img src="imagens/01.png" alt="Fotos do experimento" width="500">
<img src="imagens/02.png" alt="Fotos do experimento" width="500">


## 12. Esquema de ligação utilizado com a Heltec Lora32 

<img src="imagens/circuit_image.png" alt="Esquema de ligação" width="500">

### Sensor → Heltec

```
5V     ──────────▸ 5V
GND    ──────────▸ GND
Analog ──[10k]──▸ GPIO4
             │
           [20k]
             │
             └───▸ GND
```

## 12. Código com definição do offset próximo de zero, conversão dos dados para kPa, e exibição no OLED

<details>
<summary>Ver código C++</summary>

```cpp
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

// =========================
// SENSOR
// =========================

#define SENSOR_PIN 4

// =========================
// OLED DA HELTEC V3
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
// AUTO ZERO
// =========================

float zeroSensor = 0;

void setup() {

  Serial.begin(115200);

  analogReadResolution(12);

  // -------------------------
  // Liga a alimentação do OLED
  // -------------------------

  pinMode(36, OUTPUT);
  digitalWrite(36, LOW);

  delay(100);

  // -------------------------
  // Inicializa I2C
  // -------------------------

  Wire.begin(OLED_SDA, OLED_SCL);

  // -------------------------
  // Inicializa OLED
  // -------------------------

  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {

    Serial.println("ERRO: OLED nao encontrado!");

    while (true) {
      delay(1000);
    }
  }

  display.clearDisplay();

  display.setTextColor(SSD1306_WHITE);

  display.setTextSize(1);

  display.setCursor(0, 0);
  display.println("MPXV7002");

  display.setCursor(0, 15);
  display.println("Iniciando...");

  display.display();

  delay(2000);

  // -------------------------
  // AUTO ZERO
  // -------------------------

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

  // Tensao no GPIO4
  float tensaoADC =
    (mediaADC / 4095.0) * 3.3;

  // Recupera tensao original do sensor
  // Divisor: 10k + 20k
  zeroSensor =
    tensaoADC * 1.5;

  // -------------------------
  // Mostra zero
  // -------------------------

  Serial.println();
  Serial.println("================================");
  Serial.println("MPXV7002 - AUTO ZERO");
  Serial.println("================================");

  Serial.print("Zero encontrado: ");
  Serial.print(zeroSensor, 3);
  Serial.println(" V");

  Serial.println();
  Serial.println("Iniciando medicao...");
  Serial.println();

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

void loop() {

  // =========================
  // LEITURA DO ADC
  // =========================

  int adc = analogRead(SENSOR_PIN);

  // Tensao no GPIO4
  float tensaoADC =
    (adc / 4095.0) * 3.3;

  // Tensao real do sensor
  float tensaoSensor =
    tensaoADC * 1.5;

  // =========================
  // PRESSAO
  // =========================

  float diferencaTensao =
    tensaoSensor - zeroSensor;

  // Sensibilidade aproximada:
  // 1 V = 1 kPa

  float pressaoKPa =
    diferencaTensao / 1.0;

  // =========================
  // SERIAL
  // =========================

  Serial.print("ADC: ");
  Serial.print(adc);

  Serial.print(" | Sensor: ");
  Serial.print(tensaoSensor, 3);

  Serial.print(" V | Pressao: ");
  Serial.print(pressaoKPa, 3);

  Serial.println(" kPa");

  // =========================
  // OLED
  // =========================

  display.clearDisplay();

  // Titulo
  display.setTextSize(1);

  display.setCursor(0, 0);
  display.println("MPXV7002");

  // Pressao
  display.setTextSize(2);

  display.setCursor(0, 18);

  display.print(pressaoKPa, 2);

  display.println(" kPa");

  // Tensao
  display.setTextSize(1);

  display.setCursor(0, 48);

  display.print("V: ");
  display.print(tensaoSensor, 3);
  display.println(" V");

  display.display();

  delay(500);
}
```

</details>

---

*Fonte principal: datasheet MPXV7002DP, DS15258*