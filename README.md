# Classificação de Objetos Submarinos com Sonar (Rocha vs Mina)

## Sobre o Projeto
Este projeto tem como objetivo desenvolver um modelo de **Machine Learning** capaz de classificar objetos submarinos detetados por sinais de sonar. O modelo prevê se o objeto analisado é uma **Rocha (R)** ou um **Mina (M)**, utilizando as frequências de eco refletidas pelos objetos.

Este é um projeto clássico de **Classificação Binária** construído em Python, perfeito para demonstrar competências de tratamento de dados, treino de modelos preditivos e avaliação de performance com recurso à biblioteca **Scikit-Learn**.

## Tecnologias Utilizadas
* **Linguagem:** Python 3
* **Análise e Manipulação de Dados:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (`LogisticRegression`, `train_test_split`, `accuracy_score`)
* **Ambiente de Desenvolvimento:** Jupyter Notebook (`main.ipynb`)

## Sobre o Dataset (`data.csv`)
O dataset utilizado contém **208 amostras** de sinais de sonar.
* Cada linha representa uma leitura de sonar com **60 atributos numéricos** (que representam a energia da frequência numa faixa específica).
* A **61ª coluna** (índice 60) é a nossa variável alvo (*target*), que contém:
  * `M`: Mina (111 amostras)
  * `R`: Rocha (97 amostras)

## Estrutura e Lógica do Projeto
1. **Importação e Exploração de Dados:** Leitura do ficheiro `data.csv` com Pandas, verificação da distribuição das classes (M vs R) e das estatísticas descritivas.
2. **Separação de Dados:** Divisão das *features* (X) e *labels* (Y).
3. **Divisão Treino/Teste:** Utilização do `train_test_split` para dividir os dados em 90% para treino e 10% para teste, usando `stratify=Y` para garantir a mesma proporção de classes em ambos os conjuntos.
4. **Treino do Modelo:** Implementação do modelo de **Regressão Logística** (`LogisticRegression`).
5. **Avaliação do Modelo:** Cálculo do *Accuracy Score* (Taxa de Precisão) tanto nos dados de treino como nos dados de teste para verificar se há *overfitting*.
6. **Sistema de Previsão:** Criação de um script onde é possível inserir os 60 valores numéricos de um objeto e o modelo prever em tempo real se é uma Rocha ou uma Mina.

## Como Executar o Projeto

1. Clona este repositório para a tua máquina local:
   ```bash
   git clone https://github.com/edubrito10/Rock-vs-Mine---Prediction.git
