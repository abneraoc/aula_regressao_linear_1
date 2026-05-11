# Estatística com Python: Regressão Linear 📊

Este repositório foi desenvolvido como parte dos meus estudos na **Alura**, focado em entender como modelar relações entre variáveis e criar modelos preditivos utilizando a Regressão Linear.

## 🎯 Objetivos do Projeto

Neste projeto, apliquei conceitos fundamentais de estatística e machine learning para:

1.  **Identificar Relações Lineares:** Analisar através de gráficos de dispersão se os dados seguem uma tendência linear.
2.  **Definir Variáveis:** Diferenciar a **Variável Explicativa** (Independente - $X$) da **Variável Resposta** (Dependente - $Y$).
3.  **Ajustar o Modelo:** Utilizar bibliotecas como `Scikit-Learn` ou `StatsModels` para encontrar a reta que melhor descreve os dados.
4.  **Interpretar Coeficientes:**
    * **Intercepto ($\beta_0$):** O valor de $Y$ quando $X$ é zero.
    * **Coeficiente Angular ($\beta_1$):** O impacto unitário de $X$ sobre $Y$.
5.  **Analisar o $R^2$:** Avaliar o Coeficiente de Determinação para entender quanto da variação dos dados é explicada pelo modelo.
6.  **Previsões:** Utilizar o modelo treinado para estimar resultados para novos dados.
7.  **Qualidade do Modelo:** Avaliar os resíduos (erros) para garantir que o modelo é confiável e não possui vieses.

## 🛠️ Tecnologias Utilizadas
* Python
* Pandas (Manipulação de dados)
* Seaborn / Matplotlib (Visualização)
* Scikit-learn (Modelagem)

## 📈 Resumo Teórico

### A Equação da Regressão
A regressão linear simples tenta ajustar uma reta à nuvem de pontos seguindo a fórmula:
$$Y = \beta_0 + \beta_1 X + \epsilon$$

### Interpretação do R²
O $R^2$ varia de 0 a 1. Um $R^2 = 0.85$ indica que o modelo explica 85% da variabilidade dos dados observados.

---
> Projeto desenvolvido durante a formação de Data Science da Alura.