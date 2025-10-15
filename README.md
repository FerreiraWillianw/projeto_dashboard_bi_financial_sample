# 📊 Relatório Financeiro: Análise de Desempenho (2013 - 2014)

## Visão Geral do Projeto

Este projeto em Power BI foi desenvolvido como parte de um desafio prático, com o objetivo de consolidar as habilidades de modelagem de dados e criação de visuais. O relatório final utiliza dados financeiros fictícios dos anos de 2013 e 2014 para fornecer uma análise abrangente do desempenho de vendas, custos e lucros.

O projeto foi estruturado em três páginas principais: duas páginas replicadas de um material de referência (para garantir consistência e aderência a padrões) e uma terceira página totalmente customizada (para exercitar a criatividade e a aplicação de diferentes tipos de visuais).

## 📁 Fonte de Dados

| Detalhe | Informação |
| :--- | :--- |
| **Arquivo Utilizado** | `Financial Sample.xlsx` |
| **Período de Análise** | 2013 e 2014 |
| **Tipo de Dados** | Transações de vendas, preço de manufatura, preço de venda, lucros e descontos. |
| **Referência do Desafio** | [Repositório da Juiliana Zanelatto](https://github.com/julianazanelatto/power_bi_analyst) |

## 📈 Páginas do Relatório

O relatório final é composto por três páginas de análise, cada uma focada em um aspecto diferente do desempenho financeiro.

### Páginas 1 e 2: Análise Replicada

Estas páginas foram replicadas fielmente a partir do material do curso, garantindo o alinhamento de métricas, filtros e a disposição dos elementos visuais. O foco foi em simular um ambiente de trabalho onde a padronização e a consistência são essenciais.

### Página 3: Análise Customizada

Esta página foi desenvolvida de forma independente, focando em visuais de geolocalização e distribuição de lucro.

#### Visuais Implementados

| Tipo de Visual | Métricas Exibidas | Detalhe |
| :--- | :--- | :--- |
| **Mapa (gráfico)** | Soma de `Sales` e `Units Sold` por País | Mapa de calor para visualizar o volume e a receita por localização. |
| **Mapa (gráfico)** | Soma de `Profit` por País | Mapa de calor dedicado ao Lucro, identificando os mercados mais rentáveis. |
| **Gráfico de Pizza** | `Profit` por `Segment` | Distribuição percentual do Lucro total pelos diferentes Segmentos de Mercado. |
| **Gráfico de área** | Média de `Sales price` por `Product` | Média do valor de venda por produto. |
| **Gráfico de barra** | `Sales` por `Segment` e `Ano` | Soma de vendas por ano em cada segmento. |
| **Gráfico de barra** | `Profit` por `Mês` | Lucro por ano. |
| **Gráfico de barra** | `Sales` por `Country` | Quantidade de vendas por país. |

Durante o desenvolvimento, foram aplicadas as seguintes boas práticas de Power BI:

* **Design Aprimorado (Figma):** O layout e o design da capa da apresentação foram criados e aprimorados usando o Figma, garantindo uma estética visual superior e alinhada ao branding financeiro (com as cores `#0e4a5c`, `#487784` e `#70946e`).
* **Disposição e Layout:** A disposição dos visuais foi cuidadosamente verificada para garantir um **layout 16:9** limpo e profissional, ideal para apresentações e Power BI Service.
* **Nomenclatura:** Todos os títulos dos visuais foram modificados (`Título do Visual`, `Título do Eixo`, etc.) para nomes mais claros e contextuais (Ex: "Lucro Total por Segmento", "Vendas e Unidades Vendidas por País").
* **Dicas de Ferramentas (Tooltips):** Campos relevantes foram adicionados às dicas de ferramentas dos visuais (ex: em um visual de `Sales`, o campo `Profit` foi adicionado ao tooltip) para fornecer contexto adicional sem poluir a tela principal.
* **Publicação:** O relatório foi publicado no Power BI Service.
* **Compartilhamento:** Para fins de apresentação, o relatório foi configurado para ser compartilhado como suplemento no PowerPoint, garantindo uma visualização interativa em apresentações. O arquivo `.pbix` está salvo e disponível como backup.

---

**https://app.powerbi.com/view?r=eyJrIjoiMTYyOGY2NmEtYTVkMi00ZjJmLTkzZjctMGUyM2Y4NjQ3YzQ3IiwidCI6IjJlZmMxNDk2LTE4NTktNDEyNy1iMDc4LTUwMTBhNGZlNGI5ZiJ9**
