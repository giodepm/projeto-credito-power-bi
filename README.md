# Concessão de Crédito: análise de carteira em Power BI

Dashboard em Power BI sobre uma carteira fictícia de crédito pessoal: 40 mil propostas entre jan/2023 e dez/2025, com aprovação, valor liberado e inadimplência.

> **Autoria:** os dados fictícios, o roteiro do projeto e as medidas DAX foram criados com o Claude (Anthropic). A importação e o tratamento dos dados, a modelagem, a criação das medidas e a montagem do dashboard no Power BI foram feitos por mim, seguindo esse roteiro.

## Objetivo

Responder, a partir dos dados, três perguntas de negócio:
1. Qual produto concentra mais valor e qual tem a maior inadimplência?
2. A política de aprovação mudou ao longo do tempo? Qual foi o efeito no valor aprovado e na inadimplência?
3. Como a inadimplência varia por faixa de score e por canal de originação?

## Dados

Todos os dados são **fictícios**. Os arquivos estão na pasta `dados` (CSV, separador `;`, decimal com vírgula, datas `dd/MM/yyyy`).

| Tabela | Tipo | Linhas | Conteúdo |
|---|---|---|---|
| fPropostas | Fato | 40.000 | Proposta, data, cliente, produto, canal, valor solicitado e aprovado, score, status da proposta e do contrato |
| dClientes | Dimensão | 14.000 | Faixa etária, ocupação, UF, região e renda |
| dProdutos | Dimensão | 5 | Crédito Pessoal, Consignado, Financiamento de Veículo, Reforma e Estudantil |
| dCanais | Dimensão | 4 | Agência, App, Site e Correspondente bancário |
| dCalendario | Dimensão | 1.096 | Calendário diário de 2023 a 2025 |

## Tratamento dos dados (Power Query)

- Conversão de tipos de dados (datas, valores em decimal fixo, números inteiros), com a localidade Português (Brasil).
- Taxa de juros mensal: convertida de ponto percentual para porcentagem (divisão por 100).
- Coluna condicional `FaixaScore` (A: até 499, B: 500 a 599, C: 600 a 699, D: 700+).
- Coluna condicional `FaixaRenda` na tabela de clientes.
- Tratamento de vazios em `MotivoReprovacao` ("Não se aplica") e `StatusContrato` ("Sem contrato"). Os vazios de `ValorAprovado` foram mantidos, porque identificam as propostas reprovadas.

## Modelo de dados

Modelo em estrela, com todos os relacionamentos de muitos para um e filtro em direção única:

- `fPropostas[DataProposta]` → `dCalendario[Data]`
- `fPropostas[ClienteID]` → `dClientes[ClienteID]`
- `fPropostas[ProdutoID]` → `dProdutos[ProdutoID]`
- `fPropostas[CanalID]` → `dCanais[CanalID]`

## Medidas DAX

| Medida | O que calcula | Funções |
|---|---|---|
| Valor Aprovado | Soma do valor liberado | SUM |
| Taxa de Aprovação | Propostas aprovadas ÷ total de propostas | COUNT, COUNTROWS |
| Clientes Distintos | Clientes diferentes que pediram crédito | DISTINCTCOUNT |
| Ticket Médio | Valor médio aprovado por contrato | AVERAGE |
| Valor Inadimplente | Valor aprovado dos contratos inadimplentes | CALCULATE |
| Taxa de Inadimplência (Valor) | Valor inadimplente ÷ valor aprovado | divisão |
| Classificação de Risco | Baixo, Médio ou Alto conforme a taxa | SWITCH |
| Status da Meta de Aprovação | Compara a taxa de aprovação com a meta de 55% | IF |
| % de Participação no Valor | Fatia de cada produto no valor aprovado | ALL |
| Valor Aprovado Ano Anterior | Mesmo período do ano anterior | SAMEPERIODLASTYEAR |
| Valor Aprovado Mês Anterior | Valor do mês anterior | DATEADD |
| Valor Aprovado YTD | Acumulado do ano | TOTALYTD |

## Dashboard

![Página 1: visão geral da carteira](imagens/pagina1.png)
![Página 2: risco e inadimplência](imagens/pagina2.png)

## Principais resultados

- **Produto:** o Crédito Pessoal tem a maior taxa de inadimplência (10,6% do valor aprovado). O Financiamento de Veículo tem a maior participação no valor aprovado (33,2%). Os dois produtos de maior participação, Veículo e Consignado, têm as menores taxas de inadimplência (4,4% e 3,4%).
- **Tempo:** a taxa de aprovação caiu de 67,9% em junho para 49,4% em julho de 2024 (−18,6 p.p.) e ficou em patamar menor depois (50,7% em média, contra 65,8% antes). O valor aprovado de 2025 foi 2,35% menor que o de 2024. O valor inadimplente caiu 23,9% e a taxa de inadimplência recuou de 6,3% para 4,9%, em parte porque os contratos mais recentes tiveram menos tempo para atrasar.
- **Score e canal:** a inadimplência vai de 17,5% na faixa de score até 499 a 2,5% na faixa 700+. Em geral, só a faixa 700+ fica abaixo de 5% (na Agência, a faixa 600 a 699 também fica). O padrão de queda se repete nos quatro canais.

## Observações e limitações

- Os dados são fictícios e foram gerados para o projeto. Os resultados não representam nenhuma instituição real.
- A "taxa de inadimplência" deste projeto é **por valor** (valor aprovado dos contratos inadimplentes ÷ valor aprovado total). Os dados não têm saldo devedor nem parcelas pagas.
- A taxa de aprovação é medida por **número de propostas**, e não por valor.

## Como abrir

1. Abra `projeto_credito.pbix` no Power BI Desktop (gratuito).
2. O arquivo já contém os dados carregados. Para atualizar a partir dos CSVs da pasta `dados`, vá em **Transformar dados → Configurações da fonte de dados → Alterar origem** e aponte cada consulta para o novo caminho da pasta.

## Estrutura do repositório

```
projeto-credito-power-bi/
├── README.md
├── projeto_credito.pbix
├── projeto_credito_dashboard.pdf
├── dados/            (CSVs)
├── imagens/          (prints das páginas do dashboard)
└── docs/             (roteiro do projeto, opcional)
```
