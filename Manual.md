# 📜 Mini Manual de Uso (Interno – Daisy Seed)

Este documento descreve a função dos controles físicos e o fluxo de áudio, com base no código implementado para Daisy Seed. Serve como referência para designers ao planejar o painel e rotulagem dos controles.

---

## 🎚 Controles (Knobs – ADC)

| Knob        | Pino (Seed) | Função DSP                                                                                       |
|-------------|-------------|-------------------------------------------------------------------------------------------------|
| **Volume**  | A0 (21)     | Controle de saída (OutAmp). Mapeamento exponencial para ajuste fino de ganho.                  |
| **Decay**   | A1 (22)     | Tempo de liberação do envelope AD (DecayEnvelope).                                             |
| **Depth**   | A2 (23)     | Intensidade da modulação do LFO aplicada ao VCO (Pitch).                                       |
| **Tune**    | A3 (24)     | Afinação base do VCO. Mapeamento exponencial entre **VCO_MIN_FREQ** e **VCO_MAX_FREQ**.        |
| **Sweep**   | A4 (25)     | Varredura dinâmica do filtro VCF ou afinação (quando Sweep→Tune ativo), com resposta bidirecional. |
| **Rate**    | A5 (26)     | Velocidade do LFO (0.2Hz a 20Hz), mapeada exponencialmente (fmap).                             |

---

## 🔘 Botões (Triggers e Modos)

| Botão            | Pino (Seed) | Função no DSP                                                                                       |
|-------------------|-------------|-----------------------------------------------------------------------------------------------------|
| **Trigger 1–4**   | D21–D24     | Disparam o envelope AD e selecionam a forma de onda ativa (indexam o LFO).                        |
| **Bank Select**   | D25         | Alterna entre Banco A (ondas básicas) e Banco B (ondas harmônicas combinadas).                    |
| **Sweep→Tune**    | D26         | Redireciona o knob Sweep para controlar a afinação do VCO (em vez do filtro VCF).                 |

---

## 🔊 Lógica do Sweep e Sweep→Tune

### 🔹 **Sweep (padrão – filtro VCF)**
- Durante **Trigger pressionado:**  
  O **Sweep** controla diretamente a frequência de corte do filtro (VCF) com curva exponencial suave.  
  - Posição do knob define **cutoff** entre `VCF_MIN_FREQ` e `VCF_MAX_FREQ`.
  
- Após soltar o Trigger:  
  - O sistema interpreta a posição do knob em relação ao centro (0.5) para decidir a direção de variação:  
    - **Abaixo de 0.5 → filtro sobe (abre mais agudos).**  
    - **Acima de 0.5 → filtro desce (fecha mais).**
  - A **intensidade** depende da distância até as extremidades (0 ou 1) e é suavizada por curva quadrática.
  - O envelope ADSR influencia a transição, criando movimento dinâmico no cutoff.

### 🔹 **Sweep→Tune (ativado)**
- Quando **Sweep→Tune** está ativo, o knob **Sweep** altera a **afinação do VCO** após o disparo.  
  - Comportamento idêntico ao filtro, mas mapeado para **pitch** (VCO).  
  - Direção baseada no centro do knob:  
    - **< 0.5:** afinação sobe progressivamente.  
    - **> 0.5:** afinação desce.  
  - Intensidade modulada pela distância ao centro e pelo envelope de amplitude.

---

## 🌊 LFO – Bancos e Formas de Onda

| Trigger | **Banco A** (ondas básicas)    | **Banco B** (ondas harmônicas)                  |
|---------|---------------------------------|-------------------------------------------------|
| **1**   | Senoide (`sin`)                | `sin` + harmônico `sin(3x)` (mais rico)         |
| **2**   | Quadrada (`square`)            | `square` + harmônico `square(4x)` (mais "dura") |
| **3**   | Serra (`saw`)                  | `square` + `saw(4x)` híbrida                    |
| **4**   | Ramp (`ramp`)                  | `ramp` + harmônico `ramp(2x)` suavizado         |

- **Banco A:** Sons mais puros, simples e diretos.
- **Banco B:** Combinações harmônicas, resultando em timbres mais ricos e "cheios".

---

## 🔊 Fluxo Básico de Áudio (DSP)

- **[Triggers] ➜ [Envelope (DecayEnvelope)]**  
  Os botões de trigger disparam o envelope, reiniciando o gate e controlando a amplitude.

- **[Envelope (DecayEnvelope)] ➜ [OutAmp]**  
  O envelope gera a curva de amplitude que será aplicada ao sinal antes da saída.

- **[LFO (Rate/Depth)] ➜ [VCO (Oscilador)]**  
  O LFO modula a frequência do oscilador, criando variações periódicas de pitch.

- **[Tune Knob] ➜ [VCO (Oscilador)]**  
  Ajusta a afinação base do oscilador com mapeamento exponencial.

- **[VCO (Oscilador)] ➜ [VCF (Filtro)] ➜ [OutAmp]**  
  O oscilador gera a onda base que passa pelo filtro passa-baixa controlado pelo knob Sweep.

- **[Sweep Knob] ➜ [VCF (Filtro)]**  
  Varre a frequência de corte do filtro (cutoff) quando um trigger está pressionado.  
  ➜ Quando **Sweep→Tune** está ativo, o mesmo knob passa a controlar a afinação do VCO em vez do filtro.

- **[OutAmp (Volume)] ➜ [Saída (DAC)]**  
  O ganho final é aplicado e enviado ao conversor digital-analógico para a saída estéreo.

---

### 🔎 Resumo das relações:
- **Triggers ➜ Envelope ➜ Amplitude**
- **LFO ➜ VCO (Pitch)**
- **Tune ➜ VCO (Base Frequency)**
- **Sweep ➜ Filtro (Cutoff)** ou **Sweep ➜ VCO (Tune, se Sweep→Tune ativo)**
- **VCO ➜ VCF ➜ OutAmp ➜ Saída**
