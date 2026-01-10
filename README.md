# SQL — Projeto: Análise de um Banco de Dados de Leitura

**Descrição curta**  
Estudo exploratório em SQL sobre um banco de dados de um serviço voltado a leitores. O objetivo é extrair insights sobre comportamento de usuários, popularidade de livros, autores e editoras, e padrões de classificação — com foco em apoiar decisões de produto.

---

## Objetivo
- Investigar o catálogo e o comportamento de avaliações para orientar desenvolvimento de produto.  
- Responder perguntas específicas usando consultas SQL (quantidade de lançamentos recentes, popularidade de títulos, distribuição de avaliações, desempenho por editoras/autores etc.).

---

## Como foi realizado
- Conexão ao banco via **SQLAlchemy** (`create_engine`) e execução de consultas com **pandas** (`pd.read_sql_query`).
- Todas as consultas e análises estão no Jupyter Notebook `SQL Book Project.ipynb`.

### Trecho exemplo (conexão + query com pandas)
```py
from sqlalchemy import create_engine
import pandas as pd

engine = create_engine("postgresql://usuario:senha@host:porta/banco")  # exemplo
query = "SELECT COUNT(*) AS livros_pos_2000 FROM books WHERE publication_date > '2000-01-01';"
df = pd.read_sql_query(query, engine)
print(df)
