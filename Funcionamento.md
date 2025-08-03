# ⚙️ Funcionamento Interno e Arquitetura

Esta página descreve como o **Dub Siren** opera internamente, incluindo o fluxo de sinal, os módulos eletrônicos e os blocos de DSP utilizados.

---

## 🔧 Diagrama de Blocos – Fluxo de Sinal

![Diagrama de funcionamento interno](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d9/Signal_flow_example.svg/1200px-Signal_flow_example.svg.png)

---

## 🧩 Principais Blocos

### 1️⃣ **Oscilador Principal (VCO)**
- Baseado em ondas simples (seno, quadrada, dente de serra).
- Controlado pelos botões de **trigger**.
- Recebe modulação de pitch do **LFO**.

---

### 2️⃣ **Modulação (LFO)**
- Forma de onda selecionável (seno, triangular, quadrada).
- Controla a frequência do VCO para criar efeitos de sirene clássica.
- Parâmetros ajustáveis:
  - **Rate:** Velocidade da modulação.
  - **Depth:** Intensidade (quanto altera o pitch).

---

### 3️⃣ **Filtro (VCF)**
- Filtro passa-baixa simples para suavizar o som.
- Controlado pelo knob **Sweep**, simulando varreduras clássicas.

---

### 4️⃣ **Envelope de Amplitude**
- Envelope AD simples para moldar a saída (fade-out suave).
- Ativado junto com os botões de trigger.

---

### 5️⃣ **DAC e Saída de Áudio**
- Conversão digital-analógica feita pelo **PCM5102A**.
- Saída mono em conector P10.

---

### 6️⃣ **Interface e Controles**
- **Botões Trigger (x4):** Disparam o VCO.
- **Knobs:** Controlam modulação, filtro e volume.
- **LEDs:** Indicam disparo e alimentação.

---

## 🖥 Firmware e DSP
- Desenvolvido em **C++** usando [DaisySP](https://lib.daisysp.com/) adaptado para ESP32.
- Processamento de áudio em **48 kHz / 16-bit**.
- Controle de parâmetros em tempo real via ADCs internos.

---

## 🔋 Alimentação
- Entrada **9V DC (ponta negativa ao centro)**.
- Reguladores internos:  
  - **5V** para DAC e periféricos.
  - **3.3V** para ESP32.

---

## 🔬 Observações Técnicas
- **Isolamento de trilhas:** Áudio separado das trilhas digitais na PCB.
- **Baixa latência:** ~2ms da entrada do trigger até a saída de áudio.
- **Expansão planejada:** Entradas CV para modulação externa e MIDI IN.

---

> 📌 Veja também: [Arquivos Técnicos da Placa](./Arquivos-Tecnicos) para esquemáticos, fotoprinto e BOM completa.
