# Video Game Sales Analysis

## Descrição do Projeto

Este projeto foi desenvolvido como parte do programa de Data Science da TripleTen.

A loja online Ice, especializada na venda de videogames em diferentes regiões do mundo, pretende identificar quais fatores estão relacionados ao sucesso comercial de um jogo. Utilizando dados históricos de vendas, avaliações de usuários e críticos, gêneros, plataformas e classificações etárias, foi realizada uma análise exploratória para identificar padrões que possam auxiliar no planejamento de campanhas de marketing e na previsão de potenciais sucessos de mercado.

## Objetivo

Identificar características associadas ao desempenho comercial de videogames e gerar insights que apoiem decisões estratégicas para campanhas publicitárias futuras.

## Dataset

O conjunto de dados contém informações sobre:

* Nome do jogo
* Plataforma
* Ano de lançamento
* Gênero
* Vendas na América do Norte (NA)
* Vendas na Europa (EU)
* Vendas no Japão (JP)
* Vendas em outras regiões
* Avaliação da crítica especializada
* Avaliação dos usuários
* Classificação ESRB

## Etapas do Projeto

### 1. Preparação dos Dados

* Padronização dos nomes das colunas
* Conversão de tipos de dados
* Tratamento de valores ausentes
* Análise de registros classificados como TBD
* Criação da variável de vendas globais

### 2. Análise Exploratória

* Evolução do lançamento de jogos ao longo dos anos
* Desempenho de plataformas ao longo do tempo
* Identificação de plataformas em crescimento e declínio
* Comparação das vendas globais por plataforma
* Análise da influência das avaliações nas vendas
* Estudo da distribuição de vendas por gênero

### 3. Perfil dos Mercados Regionais

Análise dos principais mercados:

* América do Norte
* Europa
* Japão

Para cada região foram avaliados:

* Plataformas mais populares
* Gêneros mais populares
* Impacto da classificação ESRB

### 4. Testes Estatísticos

Foram realizados testes de hipótese para verificar:

1. Se as avaliações médias dos usuários para Xbox One e PC são estatisticamente iguais.
2. Se as avaliações médias dos usuários dos gêneros Action e Sports são diferentes.

## Ferramentas Utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* SciPy
* Jupyter Notebook

## Estrutura do Projeto

```text
games-project/
│
├── notebooks/
│   └── games_analysis.ipynb
│
├── data/
│   └── games.csv
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Principais Aprendizados

Durante o desenvolvimento deste projeto foram aplicados conceitos de:

* Limpeza e preparação de dados
* Análise exploratória de dados (EDA)
* Visualização de dados
* Correlação entre variáveis
* Segmentação de mercado
* Testes de hipóteses estatísticos
* Comunicação de resultados baseada em dados
