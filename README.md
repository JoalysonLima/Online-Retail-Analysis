🛍️ # Online Retail II – Data Cleaning & Machine Learning

Este projeto utiliza o dataset Online Retail II, que contém transações de uma loja de varejo online sediada no Reino Unido entre 2009 e 2011.
O objetivo principal é preparar o conjunto de dados para uso em modelos de Machine Learning, com foco em um fluxo robusto de limpeza, transformação e modelagem.

🔑 ## Objetivos do Projeto

- Realizar leitura correta das duas abas do arquivo original (2009-2010 e 2010-2011).

- Executar um processo rigoroso de limpeza de dados, removendo inconsistências e registros inválidos.

- Tratar valores nulos, duplicados e outliers.

- Criar features derivadas a partir de informações temporais e transacionais.

- Preparar o dataset para diferentes tarefas de Machine Learning.

- Predição de receita por fatura.

- Identificação de padrões de devolução/cancelamento.

⚙️ ## Principais Etapas

- Leitura e concatenação dos dados (duas abas Excel).

- Correção de tipos de dados (datas, IDs, preços, quantidades).

- Limpeza de registros.

- Remoção de itens não vendáveis (POSTAGE, BANK CHARGES, etc.).

- Filtragem de preços ou quantidades inválidas.

- Normalização de nomes de países.

- Engenharia de atributos.

- Criação da coluna Total_price (preço * quantidade).

- Extração de variáveis temporais (ano, mês, dia, dia da semana, hora).

- Codificação cíclica para atributos sazonais (mês, hora).

- Agregação por fatura (quando necessário).

- Divisão temporal em treino e teste (evitando vazamento de informação).

### Construção de Pipeline de Machine Learning com:

- Imputação de valores nulos.

- Escalonamento de variáveis numéricas.

- Codificação categórica (OneHotEncoder com tratamento de categorias raras).

- Modelo baseline (Ridge Regression).

📊 ## Tecnologias Utilizadas

- Python 3.10+

- Pandas / NumPy para manipulação de dados

- Scikit-Learn para modelagem e pipelines

- Matplotlib / Seaborn para visualização

- Jupyter Notebook para exploração interativa

📈 ## Próximos Passos

- Testar abordagem RFM para análise de clientes.

- Criar dashboard interativo em Streamlit para explorar insights.

- Avaliar métricas de negócio (ex.: LTV, churn, devoluções).