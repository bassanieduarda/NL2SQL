# NL2SQL
Aplicação NL2SQL integrada a um modelo de linguagem, desenvolvida para converter perguntas em linguagem natural em consultas SQL. O projeto possui duas versões: uma com conexão a banco de dados SQLite real e outra sem banco, em que o schema é inferido pela LLM.


# Aplicação NL2SQL integrada com LLM

Este projeto apresenta uma aplicação NL2SQL integrada a um modelo de linguagem, desenvolvida com o objetivo de converter perguntas em linguagem natural em consultas SQL.

A proposta busca facilitar o acesso a bancos de dados relacionais por usuários que não possuem conhecimento técnico em SQL, permitindo que consultas sejam formuladas de maneira simples, por meio de perguntas escritas em linguagem natural.

## Versões do projeto

O repositório contém duas versões da aplicação:

### QUALQUER_BANCO_nl2sql

Versão que realiza conexão com um banco de dados SQLite real. A aplicação lê automaticamente a estrutura do banco, identifica tabelas, colunas, tipos de dados e exemplos de valores, e utiliza essas informações para gerar um contexto enviado ao modelo de linguagem.

Com base nesse contexto, a LLM gera uma consulta SQL compatível com o banco carregado. A aplicação também valida a SQL gerada, executa a consulta e retorna o resultado ao usuário.

### SEM_BANCO_nl2sql_generico

Versão sem conexão com banco de dados real. Nessa abordagem, a estrutura do banco é inferida pela LLM a partir da pergunta feita pelo usuário.

Essa versão foi utilizada para comparação, permitindo analisar as diferenças entre a geração de SQL com base em um schema real e a geração de SQL baseada apenas em inferência.

## Tecnologias utilizadas

- Python
- SQLite
- SQLAlchemy
- Pandas
- Gradio
- LlamaIndex
- Groq
- Modelo Llama

## Objetivo

O objetivo principal do projeto é demonstrar o uso de modelos de linguagem no processo de conversão de linguagem natural para SQL, avaliando sua aplicação em cenários com e sem acesso a um banco de dados real.

## Observação

Este projeto foi desenvolvido para fins acadêmicos, como parte de um Trabalho de Conclusão de Curso em Ciência da Computação.
