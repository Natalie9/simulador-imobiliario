# Documentação Técnica: Modelo de Viabilidade Imobiliária, Crédito-Ponte e Custo de Liquidez

**Versão:** 1.0 (Base Itaú Price Fixa / SAC + Crédito Complementar Nubank)  
**Contexto Geográfico e Temporal:** Aparecida de Goiânia (GO) — Novembro/2026  
**Finalidade:** Especificação funcional, matemática e sistêmica para expansão em motores de simulação financeira de múltiplos cenários.

---

## 1. Contexto de Negócio e Premissas Estruturais

O modelo resolve um problema clássico de **restrição de liquidez inicial e risco de crédito pós-averbação** na aquisição de imóvel residencial usado, caracterizado por cinco premissas fundamentais:

1. **Ativo-Alvo e Custos Transacionais Fechados:**
   * Imóvel residencial usado avaliado em **R$ 520.000,00** (sem desconto negociado) em Aparecida de Goiânia-GO.
   * Financiamento imobiliário de **80% (R$ 416.000,00)** em **420 meses (35 anos)**, exigindo **20% de entrada (R$ 104.000,00)** à vista.
   * Despesas acessórias obrigatórias não incorporáveis ao financiamento:
     * **Tarifa de Avaliação Bancária (Itaú):** R$ 1.950,00 (na Caixa SBPE: R$ 923,04).
     * **ITBI Municipal (Aparecida de Goiânia — 2,5%):** R$ 13.000,00.
     * **Registro Cartorário (CRI) + Certidões:** ~R$ 2.750,00 (já aplicando o desconto legal de 50% para 1º imóvel no SFH).
     * **Adaptação Básica e Mudança:** ~R$ 8.500,00 (R$ 4.500,00 pintura interna lavável + R$ 4.000,00 frete e instalações).
   * **Desembolso Inicial Total ($C_{init}$):** **R$ 130.200,00** (cenário Itaú) ou **R$ 129.173,04** (cenário Caixa).

2. **Restrição de Capital Próprio e Impedimento de FGTS:**
   * Disponibilidade imediata em conta ($K_0$): **R$ 94.000,00**.
   * Saldo de FGTS existente (**R$ 17.000,00**) encontra-se bloqueado para uso na aquisição em razão de propriedade anterior de cônjuge na mesma Região Metropolitana (Senador Canedo-GO) sob regime de Comunhão Parcial de Bens. O saque inativo será liberado apenas em **março de 2028** (após completar 3 anos fora do regime CLT em nov/2027 + mês de aniversário).
   * **Déficit Base Obrigatório ($D_{base}$):**
     $$D_{base} = C_{init} - K_0 = 130.200,00 - 94.000,00 = \text{R\$ } 36.200,00$$

3. **Assimetria de Crédito Pós-Financiamento (Efeito "Porta Fechada"):**
   * A renda comprovada para fins de aprovação bancária é de **R$ 16.200,00/mês** (bolsas de pesquisa/inovação FUNAPE/UFG), impondo um teto legal de comprometimento de 30% (**R$ 4.860,00/mês**).
   * Uma vez averbado o financiamento de R$ 416.000,00 no Sistema de Informações de Créditos (SCR/Banco Central), as linhas de crédito pessoal pré-aprovadas no varejo sofrem redução drástica de limite ou elevação abrupta de taxa de juros.
   * **Regra Operacional (Trava de Ordem):** O contrato habitacional deve ser assinado **antes** da contratação do empréstimo pessoal complementar, evitando que a parcela do empréstimo reduza a margem de 30% na análise imobiliária.

4. **Engenharia de Reserva ("Seguro de Liquidez"):**
   * Em vez de contratar apenas o déficit operacional ($D_{base} = \text{R\$ } 36.200$), o tomador contrata um montante maior ($E_{total} = D_{base} + R_{alvo}$), destinando a diferença ($R_{alvo}$, padrão **R$ 15.000,00**) para uma aplicação de liquidez diária atrelada a 100% do CDI.
   * O diferencial negativo (*spread*) entre o custo do empréstimo (IOF + juros de 1,95% a.m.) e o rendimento líquido do CDI (~0,88% a.m.) é modelado como o **custo explícito de aquisição de liquidez imediata**.

5. **Amortização Acelerada com Excedente Mensal:**
   * O fluxo de caixa real da família ($Y = \text{R\$ } 19.000,00/\text{mês}$, somando R$ 16.200,00 de bolsas + R$ 2.800,00 de pensão) permite gerar superávit mensal ($S_{mensal}$) após cobrir as despesas domésticas ($G_{casa}$), a prestação habitacional ($P_{itau}$) e a prestação contratual do empréstimo ($P_{emp}$).
   * 100% de $S_{mensal}$ é direcionado mensalmente para liquidar antecipadamente as parcelas finais do empréstimo pessoal (com abatimento proporcional integral dos juros futuros, conforme Art. 52, § 2º do CDC), mantendo $R_{alvo}$ intocado em conta.

---

## 2. Arquitetura de Variáveis do Sistema

Para implementação em sistemas escaláveis, o modelo deve ser estruturado em quatro camadas de dados: **Parâmetros Constantes**, **Entradas do Usuário (Inputs)**, **Variáveis Intermediárias de Fluxo** e **Indicadores de Saída (Outputs)**.

### 2.1. Parâmetros Fixos / Constantes de Mercado ($\Theta$)
| Símbolo | Nome Técnico | Valor Padrão | Descrição e Regra Fiscal/Bancária |
| :--- | :--- | :---: | :--- |
| $D_{base}$ | `base_deficit` | `36200.00` | Diferença mínima necessária para fechar compra e mudança ($C_{init} - K_0$). |
| $N_{emp}$ | `loan_term_months` | `48` | Prazo contratual do empréstimo complementar (maximiza folga mensal obrigatória). |
| $i_{emp}$ | `loan_monthly_rate` | `0.0195` | Taxa de juros nominal mensal do empréstimo pessoal (1,95% a.m.). |
| $t_{iof}$ | `iof_upfront_rate` | `0.0338` | Alíquota efetiva teto do IOF (0,38% fixo + 0,0082%/dia limitado a 365 dias), cobrada na origem e **não restituível** em amortizações antecipadas. |
| $i_{cdi}$ | `cdi_net_monthly_rate` | `0.0088` | Rendimento líquido mensal estimado de CDB/Caixinha 100% CDI (já descontado IR regressivo e assumindo permanência $> 30$ dias para isenção de IOF regressivo). |
| $P_{price}$ | `itau_price_pmt` | `4695.00` | Parcela fixa mensal no Itaú Price Fixa (13,25% a.a. efetiva, sem TR, 420 meses). |
| $P_{sac}$ | `itau_sac_pmt_1` | `5419.25` | 1ª parcela no Itaú SAC Fixa (13,25% a.a. efetiva, simulação oficial 12/11/2026). |

### 2.2. Variáveis Independentes / Inputs do Usuário ($X$)
| Símbolo | Nome Técnico | Domínio / Faixa | Padrão | Papel no Sistema |
| :--- | :--- | :---: | :---: | :--- |
| $G_{casa}$ | `monthly_house_cost` | $[6500, 12500]$ | `9000.00` | Principal variável de controle comportamental (despesas gerais da família). |
| $R_{alvo}$ | `target_reserve` | $[0, 25000]$ | `15000.00` | Montante de liquidez extra contratado para permanecer em conta. |
| $Y$ | `monthly_income` | $[16200, 23000]$ | `19000.00` | Receita líquida mensal recorrente (bolsas + pensão). |
| $M_{itau}$ | `itau_amortization_mode` | `{'price', 'sac'}` | `'price'` | Seletor da tabela de amortização do financiamento habitacional. |

### 2.3. Equações de Transformação e Variáveis Dependentes ($Z$)

#### Passo 1: Dimensionamento do Empréstimo e Decomposição da Parcela
O empréstimo total ($E_{total}$) é particionado proporcionalmente entre o **Bloco Operacional** ($D_{base}$) e o **Bloco de Reserva** ($R_{alvo}$):

$$E_{total} = D_{base} + R_{alvo}$$

$$\alpha_{res} = \frac{R_{alvo}}{E_{total}} \quad \text{(Fração de participação da reserva no empréstimo)}$$

O fator de recuperação de capital (Tabela Price do empréstimo pessoal) é dado por:

$$F_{pmt} = \frac{i_{emp} \cdot (1 + i_{emp})^{N_{emp}}}{(1 + i_{emp})^{N_{emp}} - 1}$$

Logo, a parcela mensal obrigatória ($P_{emp}$) e a fatia atribuível exclusivamente à reserva ($P_{res}$) são:

$$P_{emp} = E_{total} \cdot F_{pmt} \qquad \text{e} \qquad P_{res} = R_{alvo} \cdot F_{pmt} = P_{emp} \cdot \alpha_{res}$$

#### Passo 2: Fluxo de Caixa Livre e Capacidade de Amortização
Definindo $P_{itau} = P_{price}$ se $M_{itau} = \text{'price'}$ ou $P_{itau} = P_{sac}$ caso contrário:

$$O_{fixo} = G_{casa} + P_{itau} + P_{emp} \quad \text{(Saídas mensais obrigatórias)}$$

$$S_{mensal} = Y - O_{fixo} \quad \text{(Excedente mensal disponível para amortização extra)}$$

#### Passo 3: Algoritmo Iterativo de Amortização Acelerada ($t = 1, 2, \dots, N_{emp}$)
Partindo de $B_0 = E_{total}$ e $J_{acum} = 0$, para cada mês $t$ enquanto $B_{t-1} > 0,01$:
1. **Juros incorridos no mês $t$:** $J_t = B_{t-1} \cdot i_{emp}$
2. **Acumulação de juros totais:** $J_{acum} \leftarrow J_{acum} + J_t$
3. **Saldo devedor atualizado antes do pagamento:** $D_t = B_{t-1} + J_t$
4. **Pagamento da parcela contratual:** $A_{reg,t} = \min(D_t, P_{emp})$
5. **Saldo após parcela regular:** $B'_{t} = D_t - A_{reg,t}$
6. **Amortização extraordinária (desconto proporcional de juros futuros):**
   $$A_{extra,t} = \begin{cases} \min(B'_{t}, S_{mensal}), & \text{se } S_{mensal} > 0 \text{ e } B'_{t} > 0 \\ 0, & \text{caso contrário} \end{cases}$$
7. **Novo saldo devedor:** $B_t = B'_{t} - A_{extra,t}$
8. **Registro do horizonte de quitação:** $T_{quit} = t$ no momento em que $B_t \le 0,01$.

#### Passo 4: Apuração do Custo Líquido Real da Reserva ($C_{liq}$)
1. **Juros atribuíveis à fatia da reserva:** $J_{res} = J_{acum} \cdot \alpha_{res}$
2. **IOF irrecuperável da fatia da reserva:** $IOF_{res} = R_{alvo} \cdot t_{iof}$
3. **Custo Bruto da Reserva:** $C_{bruto} = J_{res} + IOF_{res}$
4. **Rendimento Líquido Acumulado no CDI durante $T_{quit}$ meses:**
   $$G_{cdi} = R_{alvo} \cdot \left[ (1 + i_{cdi})^{T_{quit}} - 1 \right]$$
5. **Custo Líquido Real Total e Médio Mensal ("Prêmio do Seguro de Liquidez"):**
   $$C_{liq} = \max(0, C_{bruto} - G_{cdi}) \qquad \text{e} \qquad C_{mes} = \frac{C_{liq}}{T_{quit}}$$

---

## 3. Análise de Correlações e Sensibilidade

A tabela abaixo sintetiza as relações causais entre as variáveis de entrada e os indicadores de risco e custo do sistema:

| Variável Motora | Variável Impactada | Natureza da Correlação | Elasticidade e Comportamento Matemático |
| :--- | :--- | :---: | :--- |
| **$G_{casa}$** (Gastos da Casa) | **$S_{mensal}$** (Sobra Mensal) | **Negativa Linear ($\rho = -1,0$)** | Relação 1:1 perfeita ($\frac{\partial S_{mensal}}{\partial G_{casa}} = -1$). Cada R$ 100,00 adicionais nas despesas domésticas subtrai exatamente R$ 100,00 da capacidade de amortização. |
| **$G_{casa}$** (Gastos da Casa) | **$T_{quit}$** (Prazo de Quitação) | **Positiva Não-Linear (Convexa)** | À medida que $G_{casa}$ cresce e $S_{mensal} \to 0$, o denominador de amortização encolhe e a parcela de juros ($J_t$) passa a consumir maior fração de $P_{emp}$, alongando o prazo em degraus crescentes (de 10m a R$ 8k para 39m a R$ 12,5k). |
| **$G_{casa}$** (Gastos da Casa) | **$C_{liq}$** (Custo Líquido Total) | **Positiva Forte (Acelerada)** | Como $i_{emp} > i_{cdi}$ ($1,95\% > 0,88\%$), cada mês adicional de sobrevivência do empréstimo amplia a perda acumulada pelo *spread* negativo. |
| **$R_{alvo}$** (Reserva Alvo) | **$S_{mensal}$** (Sobra Mensal) | **Negativa Linear** | Cada R$ 1.000,00 adicionados à reserva eleva $P_{emp}$ em R$ 33,60/mês ($\frac{\partial S_{mensal}}{\partial R_{alvo}} = -F_{pmt} \approx -0,0336$). |
| **$R_{alvo}$** (Reserva Alvo) | **$C_{liq}$** (Custo Líquido Total) | **Positiva Superlinear** | Impacto duplo: aumenta proporcionalmente a base de incidência de $IOF_{res}$ e $J_{res}$ ao mesmo tempo em que reduz $S_{mensal}$, estendendo $T_{quit}$. |
| **$T_{quit}$** (Prazo Quitação) | **$C_{mes}$** (Custo Médio/Mês) | **Negativa / Amortecida** | Embora $C_{liq}$ total suba com $T_{quit}$, o custo médio mensal $C_{mes} = C_{liq}/T_{quit}$ **diminui** em prazos maiores (ex.: R$ 62/mês em 11m vs. R$ 40/mês em 29m), pois o custo fixo do $IOF_{res}$ é diluído por mais períodos e o saldo devedor cai enquanto o CDI capitaliza. |
| **$Y$** (Entradas Mensais) | **$C_{liq}$** (Custo Líquido Total) | **Negativa Não-Linear** | Simétrica e oposta a $G_{casa}$: incrementos de receita comprimem $T_{quit}$ e reduzem o custo total da reserva. |

---

## 4. Pontos de Inflexão e Regimes Operacionais do Sistema

Ao variar $G_{casa}$ dentro do domínio $[6.500, 12.500]$ (mantendo $Y = 19.000$, $R_{alvo} = 15.000$ e $M_{itau} = \text{'price'}$), o sistema apresenta **quatro regimes operacionais distintos** separados por três pontos críticos de inflexão:

```
Custo Líquido Total da Reserva (R$)
1.400 ┼                                                       ● (R$ 12,5k -> 39m | R$ 1.325)
1.200 ┼                                                 ● (R$ 12k -> 29m | R$ 1.158)
1.000 ┼                                           ● (R$ 11,5k -> 22m | R$ 1.006)
  800 ┼                                     ● (R$ 11k -> 18m | R$ 892)
  600 ┼           ●───●───●───●───●───● (R$ 7,5k a R$ 10k -> 10m a 13m | R$ 645 a R$ 745)
  400 ┼
      └───────┬───────┬───────┬───────┬───────┬───────┬───────
           R$ 7k   R$ 8k   R$ 9k  R$ 10k  R$ 11k  R$ 12k  R$ 12,5k  (Gastos Mensais da Casa)
```

### Regime 1: Zona de Alta Eficiência ($G_{casa} \le \text{R\$ } 9.500/\text{mês}$)
* **Comportamento:** A sobra mensal ($S_{mensal} \ge \text{R\$ } 3.085/\text{mês}$) supera em quase 2x o valor da parcela regular ($P_{emp} = \text{R\$ } 1.720,48$), amortizando o principal em **10 a 12 meses**.
* **Custo da Reserva:** Praticamente insensível a pequenas oscilações de gasto — varia apenas entre **R$ 645,00 e R$ 715,00 no total** (~R$ 60 a R$ 65/mês).
* **Implicação para o Sistema:** É a zona-alvo ideal. O empréstimo é liquidado antes mesmo da janela de saque do FGTS (março/2028), deixando os R$ 17.000,00 do FGTS livres para abater o saldo do financiamento imobiliário.

### Ponto de Inflexão 1: Limiar de Desaceleração ($G_{casa} \approx \text{R\$ } 10.000/\text{mês}$)
* **Gatilho Matemático:** $S_{mensal}$ cai abaixo de R$ 2.600/mês (menos de 1,5x a parcela regular).
* **Efeito:** O prazo de quitação rompe a barreira de 1 ano ($T_{quit} \ge 14 \text{ meses}$). A partir deste ponto, a inclinação da curva de custo ($\frac{\Delta C_{liq}}{\Delta G_{casa}}$) dobra de velocidade.

### Ponto de Inflexão 2: Zona de Estresse de Amortização ($G_{casa} \approx \text{R\$ } 11.000\text{ a R\$ } 11.500/\text{mês}$)
* **Gatilho Matemático:** $S_{mensal}$ reduz-se para a faixa de **R$ 1.085 a R$ 1.585/mês** (inferior a $P_{emp}$).
* **Efeito:** O prazo de quitação salta para **18 a 22 meses**, ultrapassando o marco temporal de março/2028 (Mês 16). Neste regime, a estratégia deixa de ser autossuficiente pelo fluxo mensal e passa a depender da injeção externa dos **R$ 17.000,00 do FGTS** para encerrar o contrato antes dos 2 anos. O custo líquido da reserva rompe a barreira de **R$ 1.000,00**.

### Ponto de Inflexão 3: Limite de Insolvência de Amortização ($G_{casa} \ge \text{R\$ } 12.584,52/\text{mês}$)
* **Gatilho Matemático:** $O_{fixo} = Y \implies S_{mensal} \le 0$.
* **Efeito:** A capacidade de amortização extraordinária zera completamente. O contrato passa a correr integralmente pelos **48 meses originais** ($T_{quit} = 48$), elevando o desembolso total do empréstimo de R$ 51.200,00 para **R$ 82.583,04** (R$ 31.383,04 de juros totais). Acima de R$ 12.585/mês de gastos domésticos, o orçamento entra em déficit operacional e passa a consumir a própria reserva $R_{alvo}$ para honrar as parcelas correntes.

---

## 5. Diretrizes de Expansão para Sistemas Mais Complexos

Ao evoluir este modelo para uma plataforma completa de planejamento patrimonial e gestão de passivos, recomenda-se incorporar os seguintes módulos:

1. **Motor de Cascata de Amortização Multi-Dívida (*Debt Avalanche*):**
   * Automatizar a transição de fluxo no mês $T_{quit} + 1$: assim que $B_t = 0$, redirecionar dinamicamente o montante $P_{emp} + S_{mensal}$ (R$ 5.305,00/mês no cenário base) para amortizar o saldo devedor do financiamento habitacional ($P_{itau}$), calculando a redução do prazo de 420 meses para ~80–90 meses.
2. **Injeção de Eventos Discretos de Liquidez ($E_{discreto, t}$):**
   * Permitir o cadastro de entradas pontuais datadas — especificamente o **saque do FGTS inativo (R$ 17.000,00 em $t = 16$, março/2028)**, restituições de IR ou bônus — aplicando-os automaticamente no passivo de maior Custo Efetivo Total (CET) vigente na data $t$.
3. **Simulação Estocástica de Atraso de Recebíveis (Risco de Bolsas):**
   * Introduzir choques temporários em $Y_t$ (ex.: atraso de 30 a 60 dias no repasse de bolsas de pesquisa), verificando se o saldo mínimo da reserva $R_t$ permanece positivo ($R_t > 0$) sem acionar o cheque especial ou rotativo de cartão de crédito.
4. **Comparador Multi-Institucional Dinâmico:**
   * Parametrizar simultaneamente propostas concorrentes (ex.: Itaú Price Fixa 13,25% vs. Caixa SBPE SAC 11,19% + TR, incluindo projeção de TR estocástica e diferença nas tarifas de avaliação e seguros MIP/DFI por faixa etária dos proponentes).