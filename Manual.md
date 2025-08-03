# 📜 Mini Manual de Uso (Interno – Daisy Seed)

Este documento descreve a função de cada controle físico (knobs e botões) e o **fluxo básico de áudio** do Dub Siren, baseado no código-fonte em C++ para Daisy Seed.

---

## 🎚 Controles (Knobs – ADC)

Todos os knobs são lidos via ADC da Daisy Seed e mapeados para parâmetros de DSP.

| Knob        | Pino (Seed) | Função no DSP                                    |
|-------------|-------------|--------------------------------------------------|
| **Volume**  | A0 (21)     | Ajusta o nível de saída (OutAmp). Mapeado exponencialmente para controle fino. |
| **Decay**   | A1 (22)     | Controla o tempo de liberação do envelope AD (DecayEnvelope::ReleaseValue). |
| **Depth**   | A2 (23)     | Define a profundidade da modulação do LFO aplicada ao VCO. |
| **Tune**    | A3 (24)     | Ajusta a afinação base do VCO (controle exponencial de frequência). |
| **Sweep**   | A4 (25)     | Varre a frequência do filtro VCF (ativa apenas enquanto um Trigger está pressionado). |
| **Rate**    | A5 (26)     | Define a frequência do LFO (RateValue), mapeada exponencialmente entre valores mínimos e máximos. |

---

## 🔘 Botões (Triggers e Modos)

| Botão          | Pino (Seed) | Função no Código |
|-----------------|-------------|-----------------|
| **Trigger 1–4** | D21–D24     | Disparam sons e selecionam a forma de onda ativa do LFO/VCO. |
| **Bank Select** | D25         | Alterna entre **Banco A** (ondas básicas) e **Banco B** (ondas harmônicas). |
| **Sweep→Tune**  | D26         | Redireciona o controle de Sweep para afinação do VCO. |

---

## 🔊 Fluxo Básico de Áudio (DSP)

O processamento de áudio segue o pipeline abaixo:

- **Envelope (DecayEnvelope):** gera a curva de amplitude (gate disparado pelos Triggers).
- **LFO (Lfo):** modula a frequência do VCO com profundidade definida por *Depth*.
- **VCO (Vco):** gera a onda sonora base, cuja afinação depende de *Tune* e modulação.
- **VCF (Vcf):** filtro passa-baixa controlado por *Sweep*, com comportamento distinto durante o gate.
- **OutAmp:** aplica o ganho de saída (*Volume*).

---

## 💡 Referência Visual Rápida

