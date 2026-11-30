# Store Sales – Time Series Forecasting

Trabalho final da disciplina de Machine Learning (UPF, 269922).
**Alunos:** Rodrigo Rigo e Richardson Moraes

Previsão das vendas diárias de cada família de produtos (33) em cada loja (54) de uma rede de supermercados do
Equador, para os 16 dias seguintes ao fim dos dados (16/08 a 31/08/2017). Desafio do Kaggle
[Store Sales – Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting),
avaliado pelo RMSLE.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Store_Sales_Trabalho_Final_Machine_Learning_FINAL.ipynb` | Notebook com todo o trabalho: análise exploratória, preparação, modelos e comparação |
| `requirements.txt` | Bibliotecas usadas |
| `README.md` | Este arquivo |

Os dados **não** estão incluídos (regras do Kaggle). Veja abaixo como baixar.

## Como executar

O notebook foi feito para o **Google Colab**, que já tem todas as bibliotecas instaladas.

1. **Baixe os dados** na aba *Data* do desafio no Kaggle (é preciso aceitar as regras da competição):
   `train.csv`, `test.csv`, `stores.csv`, `oil.csv`, `holidays_events.csv` e `transactions.csv`.
2. **Coloque os arquivos no Google Drive**, na pasta:
   ```
   My Drive/store-sales-time-series-forecasting/
   ```
   Se usar outra pasta, troque o caminho nas células de leitura (Seção 1) e de gravação das submissões.
3. **Abra o notebook no Colab.** O ambiente padrão (CPU) é suficiente para todas as seções.
4. **Execute em ordem**: *Ambiente de execução → Executar tudo*. Na primeira célula da Seção 1, autorize o
   acesso ao Google Drive.

Fora do Colab: `pip install -r requirements.txt` e troque a montagem do Drive (`from google.colab import drive`)
e os caminhos `/content/drive/My Drive/...` pela pasta local dos dados.

**Tempo aproximado** (Colab gratuito): Seções 1 a 6 em poucos minutos; Random Forest ~10 min (ajuste +
retreino); XGBoost ~5 min; LSTM ~900 s (cerca de 15 min, em CPU).

> Executar tudo **sobrescreve** os arquivos de submissão na pasta do Drive.

## Estrutura do notebook

| Seção | Conteúdo |
|---|---|
| 1 | Importação das bibliotecas e dos dados |
| 2 | Análise exploratória: vendas, tempo, lojas e famílias, promoções, transações, petróleo, feriados |
| 3 | Tratamento: petróleo (calendário diário e defasagem de 16 dias) e feriados |
| 4 | Cruzamento dos dados e criação dos atributos (lags de 16 dias ou mais, calendário, feriados por loja) |
| 5 | Divisão treino/validação, baseline (média de 14 dias) e regressão linear |
| 6 | Árvore de decisão |
| 7 | Random Forest |
| 8 | XGBoost |
| 9 | Rede neural LSTM |
| 10 | Comparação das técnicas (tabela, gráficos, resíduos, erro por dia) |

**Divisão dos dados:** treino de 01/06/2015 a 30/07/2017; validação nos últimos 16 dias do treino (31/07 a
15/08/2017), do mesmo tamanho do teste. Os hiperparâmetros foram escolhidos só na validação. Para a submissão,
cada modelo é treinado de novo incluindo a validação.

## Resultados

RMSLE (menor é melhor). Kaggle = pontuação pública.

| Técnica | Validação | Kaggle |
|---|---|---|
| Média 14 dias (baseline) | 0,5191 | 0,45751 |
| Regressão linear | 0,5418 | 0,48313 |
| Árvore de decisão | 0,4494 | 0,47434 |
| Random Forest | 0,4283 | 0,44159 |
| XGBoost | 0,3973 | 0,43810 |
| LSTM | 0,5031 | 0,42213 |

## Reprodutibilidade

- Semente 42 em todos os modelos (`random_state=42` e `keras.utils.set_random_seed(42)`).
- Regressão linear, árvores, Random Forest e XGBoost dão os mesmos números a cada execução.
- A LSTM pode variar um pouco entre execuções, mesmo com a semente fixa. Na primeira execução a melhor época foi a
  21, que é o número de épocas usado no retreino final.

## Arquivos gerados

Gravados na mesma pasta do Drive, no formato de submissão do Kaggle (`id,sales`):
`submission_baseline.csv`, `submission_baseline_regressao_linear.csv`, `submission_arvore_decisao.csv`,
`submission_random_forest.csv`, `submission_xgboost.csv`, `submission_lstm.csv`.
