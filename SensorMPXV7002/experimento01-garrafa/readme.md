# Diário técnico — Experimento de pressão de ar com garrafa PET

**Projeto:** MPXV7002DP + Heltec WiFi LoRa 32 V3  
**Registro:** 22/10/2026 (data exata do ensaio não informada)  
**Etapa:** Teste prático de pressão com microbomba

## Objetivo

Após validar as ligações, as leituras de ADC, o *auto-zero* e a exibição no OLED, decidi realizar um experimento com pressão de ar em uma garrafa de 2 litros, observando a resposta do sensor em condições mais próximas de uma aplicação real.

## Materiais e montagem

- **MPXV7002DP e Heltec:** mesmas ligações dos testes anteriores (5 V, GND, saída analógica no GPIO4 por divisor de 10 kΩ + 20 kΩ).
- **Garrafa PET de 2 litros:** dois pequenos furos na tampa, cada um para uma mangueira.
- **Mangueira 1:** liga a microbomba **Micro air Pump — DC 24.0** à garrafa, para entrada de ar.
- **Mangueira 2:** liga a garrafa a **uma entrada do MPXV7002DP**.
- **Segunda entrada do sensor:** permaneceu **aberta à atmosfera**, permitindo medir a pressão da garrafa em relação à pressão ambiente.
- **Alimentação da bomba:** quatro células de **4,2 V ligadas em série**, somando até **16,8 V** quando cada célula está a 4,2 V; a tensão efetiva durante o teste não foi medida/informada.
- **Interruptor:** instalado para ligar e desligar a bomba manualmente.

```text
4 células em série ── interruptor ── microbomba
                                      │
                                 mangueira 1
                                      ▼
                               GARRAFA PET 2 L
                                      │
                                 mangueira 2
                                      ▼
                              MPXV7002DP ─── outra entrada aberta ao ar
                                      │
                                Heltec / OLED
```

## Procedimento e observações

**1. Compressão manual:** com ar dentro da garrafa, apertei o recipiente com as mãos. A leitura aumentou e chegou a aproximadamente **+2 kPa**, limite superior da faixa nominal do sensor.

**2. Acionamento da bomba:** com a garrafa amassada, liguei a microbomba. A entrada de ar fez a garrafa inflar, enquanto a pressão transmitida pela segunda mangueira elevava rapidamente a leitura do sensor.

**3. Interrupção:** quando a indicação atingia aproximadamente **+2 kPa**, desliguei rapidamente a bomba, buscando evitar pressão excessiva no sensor.

## Resultado e aprendizado

O conjunto respondeu ao aumento da pressão tanto por compressão manual quanto pelo bombeamento. Como a segunda entrada do sensor ficou aberta ao ambiente, a leitura representou a **diferença entre a pressão na garrafa e a pressão atmosférica**.

O MPXV7002DP tem faixa nominal de **−2 a +2 kPa**. Chegar a **+2 kPa na indicação não prova que a pressão real tenha parado nesse valor**: acima do limite, a medição deixa de ser confiável. O experimento demonstrou resposta do sistema, mas não validou a precisão da leitura por comparação com instrumento de referência.

## Cuidados e próximos passos

A garrafa PET e a tampa não são recipientes de pressão certificados. Não repetir pressurização sem recipiente adequado, controle de pressão e dispositivo de alívio. Desligar manualmente a bomba ao ver 2 kPa não elimina o risco de picos de pressão. Também é necessário verificar a tensão nominal da bomba e a condição/proteção das células em série.

## Imagens

<img src="imagens/02.jpeg" alt="Fotos do experimento" width="500">
<img src="imagens/05.jpeg" alt="Fotos do experimento" width="500">
<img src="imagens/04.jpeg" alt="Fotos do experimento" width="500">
<img src="imagens/06.jpeg" alt="Fotos do experimento" width="300">
---

**Continuação de:** `documentacao_mpxv7002_heltec.md` — documentação das ligações, divisor de tensão, ADC, *auto-zero* e OLED.  
**Referência:** [NXP — MPXV7002 Datasheet](https://www.nxp.com/docs/en/data-sheet/MPXV7002.pdf).
