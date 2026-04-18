# Regressão Linear com Scikit-Learn

Este projeto demonstra a aplicação de um modelo de regressão linear utilizando a biblioteca Scikit-Learn para prever emissões de CO₂ com base no tamanho do motor de veículos.

## Descrição

O notebook realiza as seguintes etapas:

1. Carregamento de dados de consumo de combustível e emissão de CO₂
2. Seleção de variáveis relevantes
3. Visualização dos dados
4. Divisão em conjunto de treino e teste
5. Treinamento de um modelo de regressão linear
6. Avaliação do modelo com métricas estatísticas

## Dataset

Os dados são obtidos diretamente de uma fonte online:

- FuelConsumptionCo2.csv

Variáveis utilizadas:

- `ENGINESIZE`: Tamanho do motor
- `CYLINDERS`: Número de cilindros
- `FUELCONSUMPTION_COMB`: Consumo combinado de combustível
- `CO2EMISSIONS`: Emissão de CO₂

## Tecnologias Utilizadas

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn

## Etapas do Projeto

### 1. Importação das bibliotecas

Bibliotecas essenciais para manipulação de dados, visualização e modelagem.

### 2. Leitura dos dados

Os dados são carregados diretamente de uma URL usando o Pandas.

### 3. Análise exploratória

- Estatísticas descritivas
- Visualização com histogramas
- Gráfico de dispersão entre variáveis

### 4. Preparação dos dados

- Conversão para arrays NumPy
- Divisão em treino e teste usando `train_test_split`

### 5. Treinamento do modelo

- Uso da classe `LinearRegression`
- Ajuste do modelo aos dados de treino

### 6. Resultados do modelo

O modelo retorna:

- Coeficiente angular (peso)
- Intercepto (bias)

### 7. Avaliação

Métricas utilizadas:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Exemplo de Saída

O modelo gera uma reta de regressão ajustada aos dados de treino e imprime métricas de desempenho no conjunto de teste.

## Como Executar

1. Instale as dependências:

```bash
pip install numpy pandas matplotlib scikit-learn
```