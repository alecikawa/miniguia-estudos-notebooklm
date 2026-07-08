# 📒 Miniguia de Estudos com NotebookLM — Fundamentos de Educação Financeira Pessoal

> Caderno temático construído no **NotebookLM** como exercício de **aprendizagem ativa com IA**: curadoria de fontes abertas, engenharia de prompts e organização do conhecimento.
> **Desafio de Projeto — Bootcamp DIO.**

![status](https://img.shields.io/badge/status-conclu%C3%ADdo-brightgreen)
![tema](https://img.shields.io/badge/tema-educa%C3%A7%C3%A3o%20financeira-007fa3)
![ferramenta](https://img.shields.io/badge/ferramenta-NotebookLM-4285F4)

---

## 🗂️ Sumário

1. [Contexto e Objetivos](#-1-contexto-e-objetivos)
2. [Curadoria de Fontes](#-2-curadoria-de-fontes)
3. [Engenharia de Prompts e "Cicatrizes"](#-3-engenharia-de-prompts-e-cicatrizes-troubleshooting)
4. [Miniguia de Estudo (Entrega Final)](#-4-miniguia-de-estudo-entrega-final)
   - [Resumos estruturados](#41-resumos-estruturados)
   - [Glossário de conceitos](#42-glossário-de-conceitos)
   - [Prompts reutilizáveis](#43-prompts-reutilizáveis)
   - [Quiz de revisão](#44-quiz-de-revisão-gerado-pelo-notebooklm--prompt-crie-5-perguntas-de-múltipla-escolha)
   - [Resumo relâmpago](#45-resumo-relâmpago-30-segundos-de-revisão-gerado-pelo-notebooklm)
5. [Aprendizados](#-5-aprendizados-e-considerações-finais)

---

## 🎯 1. Contexto e Objetivos

### Assunto escolhido
**Fundamentos de Educação Financeira Pessoal** — orçamento doméstico, reserva de emergência, uso consciente do crédito e primeiros investimentos (poupança × Tesouro Direto).

### Por que esse tema?
É um assunto **introdutório**, de utilidade prática imediata e com **excelente disponibilidade de fontes abertas e confiáveis** produzidas por órgãos oficiais brasileiros (Banco Central, CVM, Tesouro Nacional, B3). Isso torna o tema ideal para testar o NotebookLM como ferramenta de estudo *grounded* (respostas ancoradas nas fontes que eu mesmo subo, com menos "alucinação").

### Objetivos de estudo
- [x] Entender o ciclo **receita → despesa → superávit/déficit** e como montar um orçamento pessoal.
- [x] Compreender o papel da **reserva de emergência** e como dimensioná-la.
- [x] Diferenciar **juros simples × juros compostos** e enxergar os juros "a favor" (investindo) e "contra" (endividado).
- [x] Conhecer os **primeiros investimentos de renda fixa** (poupança e os títulos do Tesouro Direto) e os conceitos de **risco, liquidez e rentabilidade**.
- [x] Identificar **vieses comportamentais** que atrapalham decisões financeiras.
- [x] **Meta transversal:** exercitar engenharia de prompts no NotebookLM, documentando o que funcionou e o que falhou.

---

## 📚 2. Curadoria de Fontes

5 fontes abertas (texto/PDF), todas gratuitas e de instituições oficiais, carregadas no NotebookLM:

| # | Fonte | Instituição | Tipo | Link |
|---|-------|-------------|------|------|
| 1 | **Caderno de Educação Financeira — Gestão de Finanças Pessoais** | Banco Central do Brasil (BCB) | PDF | https://www.bcb.gov.br/pre/pef/port/caderno_cidadania_financeira.pdf |
| 2 | **Portal Cidadania Financeira** (textos + Glossário Simplificado de Termos Financeiros) | Banco Central do Brasil (BCB) | Texto/Web | https://www.bcb.gov.br/cidadaniafinanceira |
| 3 | **Publicações Educacionais — Série CVM Comportamental** (vieses do investidor/poupador) | Comissão de Valores Mobiliários (CVM) | PDF | https://www.gov.br/investidor/pt-br/educacional/publicacoes-educacionais/cvm-comportamental |
| 4 | **Material Didático do Tesouro Nacional** (o que é dívida pública, títulos, como investir) | Secretaria do Tesouro Nacional | Texto/Web | https://www.tesourotransparente.gov.br/sobre/outras-informacoes-de-transparencia/material-didatico-do-tesouro-nacional |
| 5 | **Trilha: O que é e como investir no Tesouro Direto** | B3 Educação | Texto/Web | https://edu.b3.com.br/w/trilha-o-que-e-e-como-investir-no-tesouro-direto |

> 💡 **Critério de curadoria:** priorizei **fontes primárias e oficiais** (reguladores e governo) em vez de blogs comerciais, para reduzir viés de venda de produto e garantir que o NotebookLM respondesse com base em conteúdo isento. As fontes 1–3 são textos/PDF "densos" (bons para conceitos); as fontes 4–5 são mais operacionais (bons para o "como fazer").

---

## 🧪 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Esta é a parte que mais me ensinou. Registrei as **perguntas estratégicas**, as **variações de prompt** e — o mais importante — **onde a IA tropeçou** e como contornei.

### 3.1. Perguntas estratégicas elaboradas
1. Qual é a sequência recomendada para organizar as finanças pessoais, do zero ao primeiro investimento?
2. Como as fontes definem "reserva de emergência" e quanto ela deveria representar?
3. Qual a diferença entre juros simples e juros compostos, com um exemplo numérico?
4. Quais são os principais títulos do Tesouro Direto e para que serve cada um?
5. Que vieses comportamentais mais atrapalham quem está começando a investir?

### 3.2. Testes de variações de prompt

#### 🔁 Teste A — Prompt genérico × prompt estruturado

| | Prompt | Resultado |
|---|--------|-----------|
| ⚠️ **Versão 1 (aberta)** | `Fale sobre educação financeira.` | Resultado **melhor do que eu esperava**: o NotebookLM organizou sozinho a resposta em 5 pilares (relação comportamental, orçamento/poupança, crédito e juros, consumo consciente, prevenção/investimento), com citações. Mas ficou **longa** (bom para uma visão panorâmica, ruim para revisão rápida). |
| ✅ **Versão 2 (estruturada)** | `Com base apenas nas fontes, explique a sequência recomendada para organizar as finanças pessoais em etapas numeradas, do controle de gastos até o primeiro investimento. Cite de qual fonte veio cada etapa.` | Resposta **mais curta, sequencial e acionável** — vira um checklist prático, não um panorama teórico. |

> **Cicatriz 🩹:** o prompt aberto não gerou lixo (o NotebookLM é bom em auto-organizar um tema amplo), mas gerou **profundidade errada para o objetivo**. A lição real não foi "prompt vago = resposta ruim", e sim: **o formato do prompt define o formato de uso** — pergunta aberta serve para *visão geral de estudo*, pergunta fechada e sequencial serve para *checklist de ação*. Escolher mal o tipo de prompt para o objetivo é o erro mais comum.

#### 🔁 Teste B — Forçando exemplo numérico

- **Prompt fraco:** `Explique juros compostos.` → definição correta, porém abstrata.
- **Prompt forte:** `Explique a diferença entre juros simples e compostos usando um exemplo com R$ 1.000 a 1% ao mês por 12 meses. Mostre o cálculo dos dois casos.` → trouxe a lógica e o cálculo, deixando o conceito palpável.

> **Cicatriz 🩹:** conceitos quantitativos só "assentam" quando o prompt **pede um exemplo com números específicos**. Sem isso, a IA fica na definição.

#### 🔁 Teste C — Pedindo tabela comparativa

- **Prompt:** `Monte uma tabela comparando Tesouro Selic, Tesouro Prefixado e Tesouro IPCA+ nas colunas: como rende, melhor uso e nível de risco de oscilação (marcação a mercado).`
- **Resultado:** tabela limpa e reutilizável (virou a base do glossário/resumo abaixo).

> **Cicatriz 🩹:** pedir explicitamente **as colunas da tabela** evita que a IA escolha recortes irrelevantes.

#### 🔁 Teste D — Testando o limite do grounding (anti-alucinação)

- **Prompt:** `Se a informação sobre "investir em criptomoedas" não estiver nas fontes, diga claramente que não consta, em vez de complementar com conhecimento externo.`
- **Resultado real:** o NotebookLM **respeitou o limite** — respondeu que "não constam informações detalhadas sobre como investir em criptomoedas", apontou que o termo "Cripto" aparece apenas em um menu de navegação da B3 e que o "Drex – Real Digital" é citado de passagem pelo BCB, mas **sem se aprofundar usando conhecimento externo**. Resumiu corretamente no que as fontes realmente focam (renda fixa, orçamento, vieses, juros).

> **Cicatriz 🩹:** esse foi o teste mais importante para validar o NotebookLM como ferramenta de estudo **confiável**: ele não "inventou" uma resposta sobre cripto só para parecer útil — um risco real de LLMs genéricos. Isso reforça o valor de **sempre testar os limites da fonte** antes de confiar cegamente na IA.

### 3.3. Dificuldades encontradas (troubleshooting)

| Problema observado | Como contornei |
|--------------------|----------------|
| Respostas **longas e dispersas** em perguntas abertas. | Passei a **restringir formato e tamanho** ("responda em até 5 tópicos", "em uma frase"). |
| IA **misturava conceitos** de fontes diferentes sem indicar a origem. | Adicionei sempre `cite a fonte de cada afirmação` — o NotebookLM então mostra as **citações numeradas**. |
| Fonte só em **web/HTML** (B3, Tesouro Transparente) às vezes trazia menos "corpo" de texto que o PDF. | Combinei fontes: usei o **PDF do BCB** para conceito e a **web da B3/Tesouro** para o passo a passo prático. |
| Pergunta muito ampla gerava **resposta que ignorava parte das fontes**. | Quebrei em **perguntas menores e específicas** (uma ideia por prompt). |
| Risco de **extrapolação** (IA "inventar" além das fontes). | Fechei o escopo com `se a informação não estiver nas fontes, diga que não consta`. Testado na prática com o tema "criptomoedas" (ver Teste D) — o NotebookLM **não inventou**, apenas indicou onde o termo aparece de raspão nas fontes, sem se aprofundar. |
| Um dos cálculos (juros compostos) exigiu **potenciação (1,01¹²)**, que o NotebookLM não executa como calculadora exata. | O próprio modelo sinalizou o valor final como "informação externa para precisão matemática" — bom exemplo de a IA **admitir seu limite** em vez de forçar uma resposta errada. |

---

### 3.4. Respostas reais obtidas no NotebookLM (registro literal, com fontes citadas)

> Prompts rodados na íntegra sobre as 5 fontes carregadas. As perguntas de aprofundamento sugeridas pelo próprio NotebookLM ao final de cada resposta foram mantidas — mostram como a ferramenta ajuda a **encadear o estudo**.

**Prompt 1 — Sequência para organizar as finanças pessoais**
> Registro de Receitas e Despesas → Planejamento Orçamentário → Agrupamento por Categorias → Avaliação e Reflexão → Criação do Hábito de Poupar → Formação de Reserva para Imprevistos → Definição do Perfil e Objetivos → Realização do Primeiro Investimento.
> Todas as etapas foram atribuídas ao **Caderno de Educação Financeira – Gestão de Finanças Pessoais (BCB)**, com a etapa final também apoiada pela **Trilha Tesouro Direto (B3)**.

**Prompt 2 — Como montar um orçamento pessoal**
> Definição e Componentes (receitas × despesas, fixas × variáveis) → Etapas de Planejamento e Registro (registro diário com extratos/faturas/recibos) → Agrupamento e Avaliação (por categoria, refletindo sobre desperdícios) → Gestão do Superávit (poupar regularmente, "pagar-se primeiro") → Envolvimento Familiar (orçamento é mais eficaz com participação de todos).
> Fonte: Caderno de Educação Financeira – Gestão de Finanças Pessoais (BCB).

**Prompt 3 — Definição de reserva de emergência**
> Montante para enfrentar imprevistos (saúde, veículo, reparos), com foco em **segurança e tranquilidade**. Deve ficar em produtos de **alta liquidez e baixo risco** — caderneta de poupança ou Tesouro Selic — e **separada** do dinheiro do consumo diário, justamente para evitar recorrer a crédito caro (cheque especial, rotativo) em uma emergência.
> Fonte: Caderno de Educação Financeira – Gestão de Finanças Pessoais (BCB).

**Prompt 4 — Juros simples × compostos (exemplo R$ 1.000 a 1% a.m. por 12 meses)**
> **Juros simples:** R$ 10,00/mês fixos → R$ 120,00 em 12 meses → total R$ 1.120,00.
> **Juros compostos:** incidem sobre o saldo acumulado (mês 1: R$ 1.010,00; mês 2: R$ 1.020,10; mês 3: R$ 1.030,30...) → fórmula 1.000 × (1,01)¹² → total ≈ **R$ 1.126,83**.
> **Diferença:** R$ 6,83 a mais nos juros compostos — o modelo demonstrou o **crescimento exponencial**, destacando que essa lógica vale tanto a favor (investimentos) quanto contra (dívidas).
> Fonte: Caderno de Educação Financeira – Gestão de Finanças Pessoais (BCB).

**Prompt 5 — Tabela Tesouro Selic × Prefixado × IPCA+**

| Título | Como rende | Melhor uso | Risco de oscilação |
|--------|-----------|------------|---------------------|
| **Tesouro Selic** | Pós-fixado, acompanha a Selic | Reserva de emergência / curto prazo | Baixo |
| **Tesouro Prefixado** | Taxa fixa definida na compra | Objetivos de médio prazo com valor-alvo definido | Médio/Alto se vendido antes do vencimento |
| **Tesouro IPCA+** | Taxa fixa + variação do IPCA | Longo prazo / aposentadoria, proteção do poder de compra | Médio/Alto se vendido antes do vencimento |

**Prompt 6 — Vieses comportamentais e como evitá-los**
> **Busca do prazer imediato** → "pagar-se primeiro" + investimento automático. **Consumo por status/impulso** → distinguir necessidade de desejo antes de comprar. **Memória inflacionária** (hábito de gastar rápido por medo da inflação) → entender que hoje o tempo trabalha a favor de quem poupa. **Armadilha do orçamento mental** → registrar até os menores gastos numa ferramenta formal. **Excesso de confiança** → educação financeira contínua + verificar se a instituição é autorizada pelo BCB/CVM. **Marketing sedutor** (preços "quebrados", parcelas fracionadas) → sempre calcular o valor total ou o CET, nunca só a parcela.
> Fonte: Série CVM Comportamental.

**Prompt 7 — 15 termos técnicos essenciais**
> Orçamento Pessoal, Receitas, Despesas, Superávit, Juros Compostos, Troca Intertemporal, Reserva de Emergência, Liquidez, Perfil de Investidor, Custo Efetivo Total (CET), Tesouro Direto, Taxa Selic, Inflação (IPCA), Marcação a Mercado, Renda Fixa — todos definidos em frase única pelo NotebookLM (consolidados no glossário da seção 4.2).

---

## 📖 4. Miniguia de Estudo (Entrega Final)

### 4.1. Resumos estruturados

#### Módulo 1 — Nossa relação com o dinheiro
Educação financeira é um conjunto de **comportamentos e conhecimentos básicos** que ajudam a tomar decisões conscientes sobre consumo, poupança e investimento. Boas decisões individuais, somadas, influenciam toda a economia (endividamento, inadimplência). O ponto de partida é **comportamental**, não matemático: entender para onde vai o dinheiro.

#### Módulo 2 — Orçamento pessoal
O orçamento organiza a movimentação entre **receitas** (salários, comissões, rendimentos) e **despesas** (moradia, alimentação, juros), ambas podendo ser **fixas** ou **variáveis**. O processo tem 4 etapas: **planejar** (estimar com base na rotina passada) → **registrar diariamente** (extratos, faturas, recibos, sem deixar nada de fora) → **agrupar por categorias** (para ver onde o dinheiro mais sai) → **avaliar** (identificar desperdícios e gastos supérfluos).
- Se **Receitas > Despesas → superávit**: a recomendação é **"pagar-se primeiro"** — separar a poupança assim que a renda é recebida, e não esperar sobrar no fim do mês.
- **Envolvimento familiar:** o orçamento funciona melhor quando todos os membros da família participam e definem projetos comuns juntos.

#### Módulo 3 — Reserva de emergência
Montante guardado para enfrentar **imprevistos** (saúde, veículo, reparos), com o objetivo de dar **segurança e tranquilidade** e evitar o endividamento em momentos de crise.
- Deve ficar em produto de **alta liquidez e baixo risco** — caderneta de poupança ou **Tesouro Selic**.
- Deve ser mantida **separada** do dinheiro do consumo diário, para não ser gasta por impulso.
- É o **primeiro objetivo** antes de qualquer investimento de maior risco.

#### Módulo 4 — Juros e crédito
- **Juros simples:** incidem sempre sobre o valor inicial ("juros não capitalizados").
- **Juros compostos:** incidem sobre o saldo acumulado ("juros sobre juros"), crescendo de forma exponencial.
- **Exemplo prático** (R$ 1.000, 1% a.m., 12 meses): juros simples → R$ 1.120,00 (ganho de R$ 120,00). Juros compostos → R$ 1.126,83 (ganho de R$ 126,83) — uma diferença de R$ 6,83 que se amplia quanto maior o prazo.
- Essa mesma lógica exponencial trabalha **a seu favor** quando você investe e **contra você** quando se endivida (cartão rotativo, cheque especial). Por isso, ao comparar crédito, deve-se olhar o **Custo Efetivo Total (CET)** e não apenas o valor da parcela.

#### Módulo 5 — Primeiros investimentos (renda fixa)
Todo investimento se avalia por três eixos: **rentabilidade × risco × liquidez** (dificilmente se maximiza os três ao mesmo tempo).

| Título | Como rende | Melhor uso | Oscilação (marcação a mercado) |
|--------|-----------|------------|-------------------------------|
| **Tesouro Selic** | Acompanha a taxa **Selic** (pós-fixado) | Reserva de emergência | Baixíssima |
| **Tesouro Prefixado** | Taxa **fixa** definida na compra | Metas com prazo definido | Média (se vender antes do vencimento) |
| **Tesouro IPCA+** | **Inflação (IPCA) + taxa fixa** | Longo prazo / proteger poder de compra | Média a alta (se vender antes) |

- Ao comprar um título público, você **empresta dinheiro ao governo** e recebe de volta com juros.
- Investimento de **menor risco** da economia, mas atenção à **marcação a mercado**: quem vende **antes do vencimento** pode ter ganho ou perda.

#### Módulo 6 — Vieses comportamentais (CVM)
Mesmo entendendo a teoria, seis vieses atrapalham quem está começando a investir:
1. **Busca do prazer imediato** (viés do presente) — gastar tudo agora em vez de poupar. *Antídoto:* "pagar-se primeiro" + investimento automático.
2. **Consumo por status/impulso** — comprar para impressionar. *Antídoto:* diferenciar necessidade de desejo antes de decidir.
3. **Memória inflacionária** — gastar rápido por medo da inflação (herança da hiperinflação). *Antídoto:* entender que hoje o tempo trabalha a favor de quem poupa.
4. **Armadilha do orçamento mental** — perder o controle por não anotar pequenos gastos. *Antídoto:* registro diário e formal (caderno, planilha ou app).
5. **Excesso de confiança** — achar que já sabe o suficiente. *Antídoto:* educação financeira contínua + checar se a instituição é autorizada pelo BCB/CVM.
6. **Suscetibilidade ao marketing sedutor** — preços "quebrados" (R$ 0,99) ou parcelas fracionadas ("só R$ 3/dia"). *Antídoto:* sempre calcular o valor total ou o CET, nunca só a parcela.

---

### 4.2. Glossário de conceitos

> 📌 Os 15 primeiros termos são as definições **literais** retornadas pelo NotebookLM no Prompt 7 (uma frase cada, ancoradas nas fontes). Os demais foram complementados a partir das outras respostas.

| Termo | Definição resumida |
|-------|--------------------|
| **Orçamento Pessoal** | Ferramenta de planejamento financeiro para organizar e equilibrar receitas e despesas. |
| **Receitas** | Entradas de recursos financeiros — salários, comissões, aposentadorias, aluguéis recebidos. |
| **Despesas** | Gastos realizados, fixos (ex.: aluguel) ou variáveis (ex.: conta de luz). |
| **Superávit** | Quando as receitas são superiores às despesas em um determinado período. |
| **Juros Compostos** | Regime em que os juros de cada período se incorporam ao capital, rendendo novos juros sobre o montante acumulado. |
| **Troca Intertemporal** | Decisão entre gastar recursos no presente ou postergar o consumo para o futuro. |
| **Reserva de Emergência** | Montante poupado para situações inesperadas e urgentes, garantindo segurança financeira. |
| **Liquidez** | Facilidade e rapidez de converter um investimento em dinheiro sem perda significativa de valor. |
| **Perfil de Investidor** | Classificação (conservador, moderado, arrojado) conforme tolerância a risco e objetivos. |
| **Custo Efetivo Total (CET)** | Taxa percentual que revela o custo real de um empréstimo, somando juros, tarifas e impostos. |
| **Tesouro Direto** | Programa que permite a compra de títulos públicos federais diretamente por pessoas físicas via internet. |
| **Taxa Selic** | Taxa básica de juros da economia brasileira, referência para investimentos e empréstimos. |
| **Inflação (IPCA)** | Aumento generalizado de preços e a consequente perda do poder de compra do dinheiro. |
| **Marcação a Mercado** | Oscilação diária no preço dos títulos públicos, que gera ganho ou perda para quem vende antes do vencimento. |
| **Renda Fixa** | Investimento cujas regras de remuneração são conhecidas no momento da aplicação (prefixada ou pós-fixada). |
| **Déficit** | Quando as despesas superam as receitas em um período. |
| **Juros Simples** | Juros "não capitalizados", calculados sempre sobre o valor inicial (principal). |
| **Renda Variável** | Investimentos sem retorno previsível (ex.: ações). |
| **Superendividamento** | Dívidas além da capacidade de pagamento do indivíduo. |
| **Viés Comportamental** | Erro sistemático de julgamento (ex.: excesso de confiança, viés do presente) que prejudica decisões financeiras. |

---

### 4.3. Prompts reutilizáveis

Conjunto de prompts testados para **revisar o tema no futuro** dentro do NotebookLM. Copie e cole.

```text
1. Resuma em até 5 tópicos, com base apenas nas fontes, a sequência para
   organizar as finanças pessoais do zero ao primeiro investimento. Cite a
   fonte de cada tópico.

2. Explique [CONCEITO] em uma linguagem simples, como se eu tivesse 15 anos,
   e depois dê um exemplo prático com números.

3. Monte uma tabela comparativa de [ITENS] com as colunas [COLUNA 1],
   [COLUNA 2] e [COLUNA 3], usando somente o que está nas fontes.

4. Liste os 5 termos mais importantes deste tema e defina cada um em uma frase.

5. Crie 5 perguntas de quiz (com gabarito) para eu testar se entendi o
   assunto. Baseie-se apenas nas fontes.

6. Quais são os principais erros/vieses que as fontes apontam sobre este tema?
   Para cada um, sugira uma forma prática de evitá-lo.

7. Se a informação sobre [DÚVIDA] não estiver nas fontes, diga que não consta,
   em vez de inferir.

8. Gere um resumo de 1 parágrafo que eu possa reler em 30 segundos antes de
   revisar este caderno.

9. Explique juros compostos com um exemplo de R$ [VALOR] a [TAXA]% ao mês
   durante [N] meses, mostrando o cálculo.

10. Transforme o conteúdo sobre [MÓDULO] em um passo a passo acionável que eu
    possa aplicar esta semana.
```

> 🧠 **Padrão que funciona:** `escopo (só as fontes)` + `formato (tópicos/tabela/frase)` + `pedido de citação` + `exemplo com números`. Esses quatro ingredientes elevaram bastante a qualidade das respostas.

---

### 4.4. Quiz de revisão (gerado pelo NotebookLM — Prompt "Crie 5 perguntas de múltipla escolha")

1. **Sonhos e Projetos** — Qual a principal diferença entre um sonho e um projeto?
   A) O sonho é abstrato, o projeto é o sonho "no papel", com início, fim e recursos definidos ✅
   B) Não há diferença técnica
   C) Projeto é só para bens de grande valor
   D) Projeto é sempre individual

2. **Orçamento Pessoal** — Como são classificadas despesas como aluguel ou prestação de financiamento, que não variam mensalmente?
   A) Receitas Fixas B) Despesas Variáveis **C) Despesas Fixas ✅** D) Compromissos Sazonais

3. **Uso do Crédito** — O que representa o Custo Efetivo Total (CET)?
   A) Só a taxa de juros nominal B) Soma das parcelas **C) Percentual que inclui juros, tarifas, impostos e demais encargos ✅** D) Valor do IOF

4. **Poupança e Investimento** — Sobre o "tripé" liquidez/risco/rentabilidade, qual a regra geral?
   A) Dá para ter os três ao mesmo tempo B) Mais rentabilidade = menos risco **C) O que se ganha em segurança, geralmente se perde em rentabilidade ✅** D) Liquidez é render juros compostos diariamente

5. **Prevenção e Proteção** — Qual forma de lidar com riscos exige "muita disciplina" e a sorte de o imprevisto não custar mais que o acumulado?
   A) Não fazer nada B) Contratar seguro **C) Formar uma poupança para eventualidades ✅** D) Recorrer a crédito pré-aprovado

**Gabarito:** 1-A · 2-C · 3-C · 4-C · 5-C

### 4.5. Resumo relâmpago (30 segundos de revisão, gerado pelo NotebookLM)

> A educação financeira foca em atitudes conscientes para melhorar a qualidade de vida. O planejamento exige orçamentos superavitários e a distinção entre necessidades e desejos. É essencial formar reservas de emergência, compreender juros compostos e mitigar vieses comportamentais. Nos investimentos, o Tesouro Direto oferece segurança e títulos alinhados a diversos perfis.

---

## 🚀 5. Aprendizados e considerações finais

- **Curadoria importa mais que quantidade.** Poucas fontes **oficiais e isentas** renderam respostas melhores do que muitas fontes rasas.
- **Prompt é iteração, não acerto de primeira.** As melhores respostas vieram de **refinar** o prompt (escopo → formato → citação → exemplo).
- **O NotebookLM brilha no *grounding*:** ao pedir citação, dá para **auditar** cada afirmação no trecho original — ótimo para estudo crítico.
- **Pensamento crítico segue sendo humano:** a IA organiza e acelera, mas a **seleção de fontes, a validação e a síntese final** são minhas.

---

### 🔖 Como este repositório foi entregue na DIO
1. Repositório criado do zero no GitHub com nome descritivo (`miniguia-estudos-notebooklm`).
2. Todo o material organizado neste `README.md` (contexto, fontes, testes de prompt e miniguia).
3. URL do repositório colada na página do Desafio de Projeto da DIO, com descrição do tema estudado.

> Projeto desenvolvido como parte de um **Bootcamp da [DIO](https://www.dio.me/)**, explorando a IA como ferramenta de aprendizagem ativa. 💙
