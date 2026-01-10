# SQL — Projeto: Análise de um Banco de Dados de Leitura

**Descrição curta**  
Estudo exploratório em SQL sobre um banco de dados de um serviço voltado a leitores. O objetivo é extrair insights sobre comportamento de usuários, popularidade de livros, autores e editoras, e padrões de classificação — com foco em apoiar decisões de produto.

---

## Objetivo
- Investigar o catálogo e o comportamento de avaliações para orientar desenvolvimento de um novo produto.  
- Responder perguntas específicas usando consultas SQL (quantidade de lançamentos recentes, popularidade de títulos, distribuição de avaliações, desempenho por editoras/autores etc.).

---

## Como foi realizado
- Conexão ao banco via **SQLAlchemy** (`create_engine`) e execução de consultas com **pandas** (`pd.read_sql_query`).
- Todas as consultas e análises estão no Jupyter Notebook `SQL Book Project.ipynb`.

---

## Consultas principais realizadas

- Número de livros lançados depois de 01/01/2000

- Número de avaliações e classificação média por livro

- Editora com mais livros > 50 páginas

- Autor com maior média de classificação (apenas livros com ≥ 50 avaliações)

- Média de avaliações entre usuários que avaliaram > 50 livros

---

## Principais conclusões

- 819 livros foram lançados após 01/01/2000.

- Livro com mais avaliações: "Twilight (Twilight #1)" — 160 avaliações, média 3.66 estrelas.

- Editora com mais livros com >50 páginas: Penguin Books — 42 livros.

- Autoras com maior média (com pelo menos 50 avaliações): J.K. Rowling e Mary GrandPré — média 4.28 estrelas.

- Usuários que avaliaram mais de 50 livros fizeram, em média, 24 avaliações cada.

---

## 📂 Conteúdo do Repositório

- SQL Book Project.ipynb — Notebook com o código, consultas SQL e análises detalhadas.

- README.md — este arquivo.

---

## Tecnologias e bibliotecas
- Linguagens: **SQL**,**Python**  
- Bibliotecas: **pandas**, **SQLAlchemy**

---

## Contato

Willian De Souza Pereira — ws13292@gmail.com

LinkedIn: https://linkedin.com/in/willian-de-souza-pereira-b69109202

GitHub: https://github.com/willtrash

## Licença

Este repositório está disponível para estudo e demonstração. Sinta-se à vontade para clonar, adaptar e abrir *issues* com dúvidas ou sugestões.
