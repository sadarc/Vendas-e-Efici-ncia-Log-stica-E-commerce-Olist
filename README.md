# 📊 Painel de Vendas e Eficiência Logística — E-commerce Olist

## 🛠️ Tecnologias, Ferramentas e Competências Utilizadas
*   **Power BI Desktop:** Construção dos visuais, design de interface e publicação do relatório.
*   **Linguagem DAX:** Criação de modelagem analítica e métricas de negócios avançadas.
*   **Power Query (M):** Extração, transformação e carregamento (ETL) dos dados brutos.
*   **UI/UX Design:** Aplicação de Z-Layout, criação de plano de fundo customizado (Dark Premium com bordas arredondadas) e estudo de contraste para ambiente executivo.

---

## 📐 Como o Projeto Foi Feito (Passo a Passo)

### 1. Modelagem e Tratamento de Dados (ETL)
A base bruta da Olist possui um ecossistema complexo de tabelas relacionais. No Power Query, realizei as seguintes etapas:
*   Conexão e limpeza das tabelas de clientes, pedidos, itens, produtos e geolocalização.
*   Tratamento de valores ausentes e padronização dos formatos de texto e data.
*   Criação de um modelo estrela (*Star Schema*) eficiente para garantir que o cruzamento de dados por item, pedido e região não gerasse duplicidades ou lentidão no painel.

### 2. Desenvolvimento das Métricas (Engenharia de DAX)
Para responder às dores do negócio, desenvolvi cálculos sob medida:
*   **Total de Vendas Bruto (GMV):** Utilização da função iteradora `SUMX` para somar o preço do produto com o frete linha por linha antes de consolidar o total geral, eliminando distorções matemáticas.
*   **Diferenciação de Mix:** Separação precisa entre **Ticket Médio** (gasto médio por transação completa) e **PMV - Preço Médio de Venda** (valor médio de cada produto individual que sai do estoque) usando a função `AVERAGEX`.
*   **Inteligência de Tempo:** Criação de medidas de comparação Ano contra Ano (*Year-over-Year - YoY*) para calcular o crescimento percentual exato em relação ao período anterior.

### 3. Design de Interface (UI/UX)
*   **Distribuição Visual:** Organização em blocos fluidos. Filtros e KPIs principais posicionados no cabeçalho (topo) para leitura rápida. Dados logísticos à esquerda e detalhamento de performance à direita.
*   **Acessibilidade Visual:** Substituição de gráficos saturados por um visual limpo, com fontes claras contrastando sobre blocos em azul royal intermediário e fundo grafite escuro, facilitando a tomada de decisão em menos de 30 segundos.

---

## 📈 Insights Gerados para a Diretoria
1.  **Gargalo Logístico:** Identificação visual através do gráfico de dispersão de que as regiões Norte e Nordeste enfrentam custos de frete abusivos para produtos de menor valor (PMV baixo), tornando a operação menos competitiva nessas localidades.
2.  **Alavanca de Crescimento:** A categoria de *Beleza e Saúde* consolidou-se como o principal motor de tração, apresentando uma expansão de **64,3% nas vendas** e permitindo um aumento no preço médio de venda sem perder volume.
