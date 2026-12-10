# Mobilidade urbana e produtividade econômica na América Latina (2024)

## Do que se trata este projeto?

Análise de dados que cruza **congestionamento** (TomTom Traffic Index) com **indicadores econômicos** (OECD Cities: PIB per capita, desemprego, PM2.5 e população) em **15 cidades latino-americanas em 2024**.

O cenário é o de uma analista do *Latin American Development Bank*, que precisa indicar em quais cidades investir em infraestrutura de transporte.

**Principais conclusões:**
- O PIB per capita sozinho não explica o congestionamento. A população tem a relação mais forte (correlação de 0,88 com o atraso por congestionamento, contra 0,28 do PIB).
- Cidade do México, São Paulo e Bogotá são as mais congestionadas. Montevidéu, Fortaleza e Salvador são as menos.
- **Bogotá** é a cidade recomendada para priorização: tem congestionamento alto e PIB per capita abaixo da média do grupo.
- O PIB de Santiago em 2024 parece um erro de registro e precisa ser verificado.

## O que este repositório contém?

| Arquivo | Descrição |
|---|---|
| `ladb_mobility_economy_project_student_(4).ipynb` | Notebook com todo o processo: limpeza, união das bases, gráficos (boxplot, histograma e barras com eixo secundário) e resumo executivo |
| `ladb_mobility_economy_2024_clean.csv` | Dataset final limpo, com uma linha por cidade (15 linhas, 14 colunas) |
| `README.md` | Este arquivo |

## Como abrir o notebook no Colab?

Clique no botão abaixo:

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sabrinaichinose/ladb_mobility_economy_project_student/blob/main/ladb_mobility_economy_project_student_%284%29.ipynb)

Também é possível abrir pelo Colab em **Arquivo → Abrir notebook → GitHub**, colando a URL do repositório.

## Como reproduzir a análise?

1. Abra `ladb_mobility_economy_project_student_(4).ipynb` (Colab ou Jupyter).
2. Disponibilize os dois arquivos originais do curso, `tomtom_traffic.csv` e `oecd_city_economy.csv`. **O notebook não baixa os dados**: ele os lê de `/datasets/`, caminho do ambiente do curso. No Colab, faça upload dos arquivos no painel lateral e ajuste os caminhos na célula "Carregar arquivos".
3. Execute as células em ordem (**Ambiente de execução → Executar tudo**). As etapas são: carregar e explorar, limpar e padronizar, filtrar 2024, agregar o tráfego por cidade, unir com a economia, gráficos e exportação do CSV.
4. O resultado é o arquivo `ladb_mobility_economy_2024_clean.csv`, igual ao deste repositório.

**Bibliotecas:** pandas, NumPy, seaborn e Matplotlib (já vêm instaladas no Colab).

*Autora: Sabrina*
