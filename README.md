# 🏠 Previsão de Preço de Casas - Aprendizado de Máquina

Este projeto tem como objetivo prever o valor mediano de casas na Califórnia utilizando técnicas de Machine Learning e regressão.

---

# Objetivo

Criar um modelo de regressão capaz de prever a variável `median_house_value`, representando o valor mediano das casas com base em características demográficas, geográficas e estruturais dos distritos da Califórnia.

---

# Base de dados

Foi utilizada a base de dados California Housing, contendo informações como:

- latitude;
- longitude;
- renda mediana;
- quantidade de cômodos;
- população;
- proximidade do oceano;
- valor mediano das casas.

---

# Etapas do projeto

- Carregamento dos dados
- Análise exploratória
- Visualização geográfica dos distritos
- Análise de correlação entre variáveis
- Criação de novas features
- Separação entre treino e teste
- Criação de pipelines de pré-processamento
- Tratamento de valores ausentes
- Codificação de variáveis categóricas
- Treinamento de modelos de regressão
- Avaliação dos modelos
- Otimização com GridSearchCV

---

# Tratamento dos dados

As variáveis numéricas receberam:

- imputação pela mediana utilizando `SimpleImputer(strategy='median')`

As variáveis categóricas receberam:

- imputação pela moda utilizando `SimpleImputer(strategy='most_frequent')`
- transformação com `OneHotEncoder`

Também foram criadas novas variáveis derivadas, como:

- cômodos por domicílio;
- população por domicílio;
- proporção de quartos por cômodo.

---

# Pipeline de pré-processamento

Foi utilizado `Pipeline` junto com `ColumnTransformer` para automatizar:

- criação de novas features;
- imputação de valores ausentes;
- tratamento de colunas categóricas;
- transformação dos dados para modelagem.

---

# Modelos utilizados

Foram testados modelos como:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

---

# Otimização

Foi utilizado:

```python
GridSearchCV
```

para testar diferentes combinações de hiperparâmetros e encontrar a melhor configuração do modelo.

---

# Métricas utilizadas

As principais métricas de avaliação foram:

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score

---

# Resultado

O projeto permitiu construir um pipeline completo de Machine Learning para regressão, envolvendo desde análise exploratória até otimização de hiperparâmetros.

Mais importante do que apenas obter métricas melhores, o principal objetivo deste projeto foi consolidar conceitos fundamentais de Ciência de Dados e Aprendizado de Máquina, como:

- criação de pipelines;
- engenharia de atributos;
- tratamento de valores ausentes;
- One Hot Encoding;
- validação de modelos;
- generalização;
- overfitting e underfitting;
- GridSearchCV;
- organização de fluxo utilizando a metodologia SEMMA.

Mesmo entendendo que ainda existem muitas possibilidades de melhoria e otimização, considero este projeto uma etapa extremamente importante no meu processo de aprendizado na área de Ciência de Dados.

Esta foi minha primeira versão do projeto de regressão completa utilizando pipelines mais estruturados e engenharia de atributos.

Pretendo revisitar este projeto futuramente para:

- testar modelos mais avançados;
- melhorar a engenharia de atributos;
- aplicar técnicas mais robustas de validação;
- explorar ensemble methods;
- otimizar hiperparâmetros de forma mais refinada;
- comparar desempenho entre diferentes abordagens.

O objetivo principal desta versão foi consolidar a base necessária para projetos futuros mais robustos e profissionais.
