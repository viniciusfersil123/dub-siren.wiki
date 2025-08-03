# ⚙️ Funcionamento Interno e Arquitetura

Esta página descreve como o **Dub Siren** opera internamente, incluindo o fluxo de sinal, os módulos eletrônicos e os blocos de DSP utilizados.

---

## 🔧 Diagrama de Blocos – Fluxo de Sinal

```mermaid
graph LR
A[Botões Trigger] --> B[VCO - Oscilador]
B --> C[LFO (Modulação)]
C --> B
B --> D[Filtro (VCF)]
D --> E[Envelope de Amplitude]
E --> F[Saída de Áudio (DAC PCM5102)]
G[Knobs (Rate, Depth, Sweep, Volume)] --> B
G --> C
