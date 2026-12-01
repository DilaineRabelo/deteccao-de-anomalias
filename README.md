# 💳 Detecção de Fraudes em Cartões de Crédito com Machine Learning

## 📌 Sobre o Projeto

Este projeto foi desenvolvido como parte de um desafio da **Digital Innovation One (DIO)**, com o objetivo de aplicar técnicas de Machine Learning na identificação de transações fraudulentas em cartões de crédito.

O principal desafio está no desbalanceamento da base de dados: aproximadamente 99,8% das transações são legítimas, enquanto apenas 0,17% correspondem a fraudes.

Nesse cenário, a acurácia não é suficiente para avaliar um modelo, sendo necessário utilizar métricas como **Recall, Precisão e F1-Score**, que permitem analisar melhor a capacidade de identificação das fraudes.

## 🎯 Objetivos

- Explorar e compreender a base de dados de transações financeiras.
- Realizar o tratamento e a preparação dos dados.
- Aplicar técnicas para lidar com o desbalanceamento das classes.
- Treinar e comparar diferentes algoritmos de classificação.
- Avaliar os modelos utilizando métricas adequadas.
- Ajustar o limiar de decisão para melhorar a identificação de fraudes.
- Interpretar as previsões utilizando técnicas de explicabilidade, como SHAP.

## 📂 Base de Dados

Foi utilizado o dataset **Credit Card Fraud Detection**, disponibilizado pelo TensorFlow.

🔗 [Acessar dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

A base contém transações realizadas com cartões de crédito, incluindo:

- `Time`: tempo decorrido entre a primeira transação e a transação analisada.
- `Amount`: valor da transação.
- `V1` a `V28`: variáveis transformadas por PCA para preservar a privacidade dos dados.
- `Class`: variável alvo, indicando se a transação é fraudulenta.

| Classe | Descrição |
|---|---|
| 0 | Transação legítima |
| 1 | Transação fraudulenta |

O dataset é carregado diretamente pelo link, sem necessidade de armazenar o arquivo no repositório.

## 🛠️ Tecnologias e Bibliotecas

As principais ferramentas utilizadas no desenvolvimento foram:

- **Python** – Linguagem de programação.
- **Google Colab** – Ambiente de desenvolvimento do notebook.
- **Pandas** – Manipulação e análise dos dados.
- **NumPy** – Operações matemáticas e tratamento de dados.
- **Matplotlib e Seaborn** – Visualização de dados.
- **Scikit-learn** – Pré-processamento, treinamento e avaliação dos modelos.
- **XGBoost** – Algoritmo de classificação.
- **SHAP** – Interpretação e explicabilidade dos modelos.

## 🔎 Etapas do Projeto

### 1. Análise Exploratória dos Dados (EDA)

- Carregamento da base de dados.
- Visualização das primeiras linhas.
- Análise da estrutura e dos tipos de dados.
- Verificação de valores ausentes.
- Análise da distribuição das classes.
- Identificação do percentual de transações fraudulentas e legítimas.

### 2. Pré-processamento

- Aplicação de transformação logarítmica na variável `Amount`, utilizando `np.log1p`.
- Padronização das variáveis com `StandardScaler`.
- Separação dos dados em conjuntos de treino e teste.
- Utilização de `stratify` para preservar a proporção das classes durante a divisão.

### 3. Treinamento dos Modelos

Foram considerados diferentes algoritmos de classificação:

- **Regressão Logística:** utilizada como modelo baseline.
- **Random Forest:** modelo baseado em múltiplas árvores de decisão, utilizando `class_weight='balanced'` para lidar com o desbalanceamento.
- **XGBoost:** algoritmo baseado em Gradient Boosting.

### 4. Avaliação dos Modelos

A comparação dos modelos considera principalmente as métricas da classe de fraude:

- **Recall:** percentual de fraudes reais identificadas corretamente.
- **Precisão (Precision):** percentual das transações classificadas como fraude que realmente eram fraudulentas.
- **F1-Score:** média harmônica entre precisão e recall.
- **Matriz de Confusão:** permite visualizar os acertos e erros das classificações.

Também são utilizadas curvas ROC e Precision-Recall para analisar o desempenho dos modelos.

### 5. Otimização

- Criação de pipelines utilizando `Pipeline`.
- Ajuste do limiar de decisão de 0,5 para 0,3.
- Aplicação do `GridSearchCV` para testar diferentes hiperparâmetros.
- Seleção de configurações considerando o recall da classe de fraude.

### 6. Explicabilidade com SHAP

Foi utilizada a biblioteca SHAP para compreender como as variáveis influenciam as previsões do modelo.

A análise permite identificar quais características tiveram maior influência na classificação de uma transação como fraudulenta ou legítima, tornando as decisões do modelo mais interpretáveis.

## 📊 Resultados

Os resultados serão apresentados no notebook por meio de tabelas, relatórios de classificação, matrizes de confusão e gráficos.

| Modelo | Recall | Precisão | F1-Score |
|---|---|---|---|
| Regressão Logística | A preencher | A preencher | A preencher |
| Random Forest | A preencher | A preencher | A preencher |
| XGBoost | A preencher | A preencher | A preencher |
| Modelo otimizado | A preencher | A preencher | A preencher |

**Limiar de decisão escolhido:** A preencher.

**Principais variáveis identificadas pelo SHAP:** A preencher após a análise.

A escolha do modelo final considera o equilíbrio entre a identificação de fraudes e a quantidade de falsos positivos, priorizando o desempenho na classe minoritária.

## 🚀 Como Executar

1. Clone este repositório:

```bash
git clone https://github.com/SEU-USUARIO/deteccao-fraudes-cartao.git
```

2. Acesse o repositório:

```bash
cd deteccao-fraudes-cartao
```

3. Abra o notebook no Google Colab ou Jupyter Notebook.

4. Execute as células em ordem, desde o carregamento dos dados até a avaliação e interpretação dos modelos.

**Observação:** É necessário ter conexão com a internet para carregar o dataset diretamente do link disponibilizado.

## 📁 Estrutura do Repositório

```text
deteccao-fraudes-cartao/
│
├── deteccao_fraudes_cartao.ipynb
├── README.md
└── requirements.txt
```

## 📚 Aprendizados

Durante o desenvolvimento deste projeto, os principais conhecimentos trabalhados foram:

- Análise exploratória de dados.
- Pré-processamento e padronização de variáveis.
- Classificação com Machine Learning.
- Tratamento de bases desbalanceadas.
- Avaliação de modelos com métricas de classificação.
- Ajuste de hiperparâmetros.
- Otimização do limiar de decisão.
- Interpretabilidade de modelos utilizando SHAP.

## 👨‍💻 Autor

Desenvolvido como projeto prático de estudos em **Ciência de Dados e Machine Learning**, durante a formação na Digital Innovation One (DIO).

🔗 **GitHub:** [Meu perfil](https://github.com/SEU-USUARIO)

---

⭐ Se este projeto foi útil ou interessante, fique à vontade para deixar uma estrela no repositório!
