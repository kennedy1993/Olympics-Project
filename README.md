# 🏅 Olympics Data Intelligence — Análise Histórica e Estratégica

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data_Manipulation-150458?style=flat-square&logo=pandas)
![SciPy](https://img.shields.io/badge/SciPy-Estatística-8CAAE6?style=flat-square&logo=scipy)
![Status](https://img.shields.io/badge/Status-Concluído-success?style=flat-square)

## 📌 Visão Geral
Este projeto de **Data Science e Analytics** realiza um mergulho profundo em mais de um século de microdados dos Jogos Olímpicos modernos (1896 a 2016). 

Indo além de contagens simples, a análise aplica rigor metodológico e estatístico para extrair insights sobre geopolítica esportiva, demografia, evolução da inclusão de gênero e a correlação entre biotipo físico e o alto rendimento.

## 🎯 Objetivos de Negócio (Linhas de Investigação)
1. **Geopolítica e Performance:** Quais nações dominam o quadro de medalhas quando removemos a inflação de dados gerada por esportes coletivos?
2. **Demografia e Inclusão:** Qual é a trajetória histórica da representatividade feminina nas Olimpíadas?
3. **Vantagem Antropométrica:** Existe comprovação estatística de que a altura influencia na conquista de medalhas na elite esportiva?

## 🛠️ Metodologia e Tecnologias
- **Linguagem & Ambiente:** Python, Google Colab / Jupyter Notebook.
- **Engenharia de Dados:** `Pandas` e `NumPy` para higienização de nulos, tratamento de duplicidades e reestruturação de granularidade (ex: agrupamento por *evento único* para auditoria de medalhas).
- **Estatística Aplicada:** `SciPy` para testes de hipótese não paramétricos (Teste de Mann-Whitney U).
- **Visualização de Dados:** `Matplotlib` e `Seaborn` para storytelling visual.

## 📊 Principais Descobertas e Insights

### 1. A Trajetória da Equidade de Gênero
A análise temporal revelou um crescimento exponencial e sustentado da representatividade feminina, saltando de **0%** (1896) para **45,03%** do corpo total de atletas únicos nos Jogos de Verão de 2016.

### 2. Hegemonia Geopolítica Auditada
Para evitar que esportes coletivos (como futebol, onde ~18 atletas ganham medalhas por um único evento) distorcessem o ranking de nações, foi aplicada uma consolidação por *Evento Único*. O ranking corrigido confirmou o domínio do eixo histórico:
1. **Estados Unidos:** 1.131 medalhas de Ouro.
2. **Rússia (e antigas federações):** 727 medalhas de Ouro.
3. **Alemanha:** 578 medalhas de Ouro.

### 3. Vantagem Física e Rigor Estatístico
Através do Teste de Hipótese (Mann-Whitney U), comprovou-se de forma estatisticamente significativa (*p-valor < 0.05*) que **atletas medalhistas possuem uma estatura média superior à dos não medalhistas** (177,55 cm versus 174,96 cm), rejeitando categoricamente a hipótese de que essa diferença seja obra do acaso.

## 📂 Estrutura do Repositório
- `olympics_data_intelligence.ipynb`: Notebook completo com todo o código Python, racional analítico, testes estatísticos e gráficos pré-renderizados.
- `df_clean_olimpiadas.csv`: Base de dados tratada e higienizada.
- `kpis_olimpicos_globais.csv` / `ranking_historico_paises.csv`: Artefatos de dados exportados.

## 💡 Recomendações Estratégicas para Comitês Olímpicos
- **Peneiras Inteligentes:** Otimizar os critérios antropométricos em programas de detecção de talentos com base no mapeamento físico gerado por modalidade.
- **Fomento Feminino:** Direcionar investimentos estratégicos equitativos para categorias femininas, visto o volume e densidade competitiva consolidados no cenário atual.

---
*Desenvolvido por Kennedy - Focado em extrair inteligência real a partir de dados complexos.*
