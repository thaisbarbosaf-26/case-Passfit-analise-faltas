# Case PassFit — Análise de Faltas em Aulas Reservadas

Estudo de caso prático desenvolvido com foco em transformar dados brutos em recomendações de negócio.

*OBS*: _Os dados são fictícios, criados para fins de estudo._

## 1. O Problema
Academias parceiras da PassFit relataram um alto volume de faltas (*no-show*) em aulas reservadas, gerando vagas vazias, perda de receita e experiência prejudicada.

* **Pergunta de Análise:** Qual foi a taxa de faltas nas reservas das academias parceiras entre março e maio de 2026 (900 reservas), e quais fatores concentram essas ausências?
* **Métrica Principal:** `Taxa de faltas = reservas com falta / total de reservas`

## 2. Resposta Executiva
A taxa geral de faltas foi de 10,6% (95 de 900 reservas), concentrando-se em reservas feitas com muita antecedência (11–14 dias), na ausência de lembretes e no plano Corporativo, com destaque para a modalidade Spinning e a Academia C.

## 3. Hipóteses que podem justificar as faltas

| Hipótese | Resultado | O que os dados mostram | 
| :--- | :--- | :---   |
| Reservas com maior antecedência têm mais falta que as de 0–4 dias | ✅ Confirmada | 4,3% (0–4 dias), 17,9% (5–10) e 57,4% (11–14) |
| As faltas se concentram em certos horários | ❌ Descartada | Pouca diferença: de 8,9% (manhã) a 11,5% (noite) |
| Quem não recebe lembrete falta mais | ✅ Confirmada | 18,1% sem lembrete e 5,7% com lembrete |

## 4. Tratamento de dados

| Etapa | O que foi feito |
| :--- | :--- |
| Duplicados | 910 registros importados; 10 duplicados removidos, restando 900 |
| Padronização | "Func." e "Funcinal" unificados como "Funcional" |
| Valores vazios | 22 reservas sem antecedência classificadas como "Não informado" |
| Novas colunas | `faltou` (1 = faltou, 0 = compareceu) e `faixa_antecedencia` |

## 5. Principais Evidências
* **Antecedência e Lembrete:** Reservas feitas com 11–14 dias têm 57,4% de falta (vs. 4,3% em 0–4 dias e 17,9% em 5–10 dias). Com o envio de lembrete nessa faixa, a taxa cai de 67,6% para 44,4% (e em 5–10 dias cai de 29,5% para 7,8%).
* **Tipo de Assinatura:** O plano Corporativo registra 20,1% de falta (vs. 5,9% no Individual) e mantém taxa superior em todas as faixas de antecedência (ex.: 64,1% vs. 45,5% em 11–14 dias).
* **Modalidade e Unidade:** Spinning tem a maior taxa de ausência entre modalidades (17,5%), e a Academia C lidera o pior desempenho entre unidades (14,0%).

<img width="970" height="319" alt="image" src="https://github.com/user-attachments/assets/513a7a9e-6028-4552-9c80-fb078a1fc652" />

<p align="center">
<img width="573" height="319" alt="image" src="https://github.com/user-attachments/assets/b3a096eb-1820-478b-b707-1b5d9e2c87d5" />

<img width="572" height="325" alt="image" src="https://github.com/user-attachments/assets/6991f5a0-af1b-4426-9949-9dbed950d167" />
</p>
<img width="484" height="316" alt="image" src="https://github.com/user-attachments/assets/db569456-c725-4020-943d-5d5403ed075e" /> <img width="484" height="314" alt="image" src="https://github.com/user-attachments/assets/910bd48d-433f-4310-a96e-c53f8703d1e9" />

## 6. Plano de Ação Recomendado

| Ação | Responsável | Métrica de Sucesso |
| :--- | :--- | :--- |
| **1. Automatizar lembrete 24h antes** com confirmação/cancelamento rápido, priorizando reservas feitas com 5+ dias. | Marketing / CRM | Reduzir falta em 11–14 dias de 57,4% para < 45% em 60 dias. |
| **2. Criar regra de compromisso para plano Corporativo** ex.: restringir reservas para até 5–7 dias de antecedência. | Produto / Parcerias | Reduzir falta nas reservas Corporativas de 11–14 dias (64,1%) em ≥ 15 p.p. em 60 dias. |
| **3. Auditoria local na Academia C e aulas de Spinning** (checar horários, lotação e fila de espera). | Operações / Parcerias | Reduzir falta da Academia C (14,0%) e Spinning (17,5%), abaixo de 10% e enviar lembrete em pelo menos 70% das reservas, no próximo trimestre. |

* **Próximo passo:** Verificar a possibilidade de rodar um piloto de 30 dias na Academia C e nas aulas de Spinning com lembrete 24h antes + confirmação de presença para validar a eficácia antes de expandir para todas as bases.

## 7. Limites da Análise
* Base de apenas 3 meses (mar–mai/2026; 900 reservas, sendo 22 sem informação de antecedência).
* Ausência de variáveis externas (clima, feriados, trânsito e eventos locais).

## 8. Arquivos do Repositório
* `case_passfit_recomendacao.pdf` — Página executiva de recomendação.
* `case_passfit.xlsx` — base tratada, tabelas dinâmicas, documentação e limpeza.
* `case_passfit_raw.csv` — base de dados bruto.
---
**Ferramentas utilizadas:** Excel (limpeza de dados, fórmulas condicionais e Tabelas Dinâmicas) e Gemini (apoio na estruturação de hipóteses, revisão ortográfica).


