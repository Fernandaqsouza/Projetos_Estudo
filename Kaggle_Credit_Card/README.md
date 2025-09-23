# Projeto de Previsão de Aprovação de Cartão de Crédito

## Fontes dos Dados

-   Base de dados retirada do
    [Kaggle](https://www.kaggle.com/datasets/rohitudageri/credit-card-details/data)\
-   Arquivos utilizados: `Credit_card.csv` e `Credit_card_label.csv`

## Objetivo do Projeto

Definir o melhor modelo de predição para prever a aprovação ou rejeição
de um cartão de crédito com base nas características do cliente.

## Etapas do Projeto

1.  **Importação dos Dados e Bibliotecas**
    -   Bibliotecas: `pandas`, `numpy`, `matplotlib`, `seaborn`,
        `scikit-learn`, entre outras.
    -   Importação e junção das bases de dados.
2.  **Análise Exploratória**
    -   Avaliação da estrutura da base (1548 registros, 19 colunas).
    -   Identificação de valores ausentes e inconsistências.
    -   Análise estatística descritiva.
    -   Visualizações gráficas para compreender o perfil dos clientes.
3.  **Pré-processamento dos Dados**
    -   Tratamento de valores ausentes.
    -   Ajuste das variáveis categóricas e numéricas.
    -   Exclusão de variáveis inconsistentes.
4.  **Modelagem Preditiva**
    -   Teste com diferentes algoritmos de Machine Learning:
        -   Regressão Logística
        -   Naive Bayes
        -   Árvore de Decisão
        -   SVM
    -   Divisão treino/teste.
    -   Avaliação de métricas: *accuracy*, *precision* e *recall*.

## Conclusão

-   A base apresentou forte desbalanceamento entre classes (maioria
    aprovada).
-   As variáveis de identificação e inconsistentes foram descartadas.
-   Os modelos foram avaliados, destacando-se pela boa performance em
    termos de acurácia e métricas de classificação.
-   O projeto forneceu experiência prática em **análise exploratória**,
    **tratamento de dados** e **avaliação de modelos de machine
    learning** para problemas de classificação binária.
