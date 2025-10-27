# 🏘️ Módulo 34 - Regressão: Conceitos Avançados (Previsão de Aluguel)

Este repositório contém o projeto prático do **Módulo 34: Regressão - Conceitos Avançados** do curso Profissão Cientista de Dados.

O objetivo do projeto é construir e avaliar um modelo de Regressão Polinomial para prever o valor do aluguel (`Valor Aluguel`) de imóveis, utilizando variáveis preditoras do *dataset* fornecido.

---

## 🎯 Objetivo Principal

Realizar a previsão do `Valor Aluguel` de imóveis utilizando a **Regressão Polinomial**, escolhendo uma variável independente diferente de `Valor Condominio` para modelagem.

## ✨ Conceitos e Tópicos Abordados

O projeto explora e demonstra a aplicação prática dos seguintes conceitos avançados em regressão:

* **Regressão Polinomial:** Modelagem de relações não-lineares entre variáveis.
* **Avaliação de Modelos:** Métricas para medir a performance da regressão (e.g., R-squared, MSE).
* **Técnicas de Regularização:** Compreensão e aplicação das diferentes penalidades para evitar *overfitting* e lidar com multicolinearidade:
    * **Ridge Regression (L2):** Redução de coeficientes.
    * **Lasso Regression (L1):** Eliminação de variáveis (sparse models).
    * **Elastic Net (L1 + L2):** Combinação das penalizações de Lasso e Ridge para modelos mais robustos.

## 📁 Estrutura do Projeto

* `Profissao_Cientista_de_Dados_M34_Pratique (1).ipynb`: O notebook principal contendo toda a análise exploratória, pré-processamento de dados, construção e avaliação do modelo de Regressão Polinomial e as discussões sobre regularização.
* *O dataset não está incluído no repositório, mas deve ser carregado ou obtido conforme as instruções do curso.*

## ⚙️ Tecnologias Utilizadas

O projeto foi desenvolvido em ambiente Python utilizando as seguintes bibliotecas:

* `Python 3.x`
* `Pandas`: Manipulação e análise de dados.
* `Scikit-learn`: Implementação dos modelos de Regressão Polinomial e Regularização (Lasso, Ridge, Elastic Net).
* `Matplotlib / Seaborn`: Visualização de dados e resultados.
