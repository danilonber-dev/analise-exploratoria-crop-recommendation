# analise-exploratoria-crop-recommendation
# Análise Exploratória e Modelagem Estatística: Crop Recommendation

Projeto final do curso de Introdução à Ciência de Dados (Grupo PANDA, UFSCar/UNESP).

## Objetivo
Investigar como condições de solo (N, P, K, pH) e de clima (temperatura,
umidade, chuva) variam entre 22 culturas agrícolas.

## Base de dados
[Crop Recommendation Dataset (Kaggle)](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset):
2.200 registros, 8 colunas.

## Métodos
Análise descritiva, ANOVA e MANOVA, teste de Tukey, Kruskal-Wallis,
correlações (Pearson e Spearman), regressão linear múltipla e Random Forest.

## Principais resultados
- A cultura explica cerca de 85% da variação da chuva e de 90% a 99,6% da de N, P e K.
- O pH tem associação mais moderada com a cultura (η² = 0,37).
- A umidade foi a variável mais importante para classificar as culturas (acurácia de 99,5%).

## Tecnologias
Python, pandas, matplotlib, seaborn, scipy, statsmodels, scikit-learn.

## Como executar
Abra o notebook no Google Colab, baixe a base no link acima e envie o CSV quando solicitado.
