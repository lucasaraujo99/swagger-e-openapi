# Ecossistema Swagger

O Swagger é um ecossistema usado para criar, visualizar a documentar APIs e trabalha em cima dos documentos OpenAPI

## Open API

Documentos Open API guardam informações como:

- quais endpoints existem?
- quais parâmetros recebe?
- quais respostas devolve?
- quais erros podem acontecer?
- precisa de autenticação?
- exemplos de JSON?

## Swagger

- **Swagger UI:** ele lê o OpenAPI e gera automaticamente uma interface

- **Swagger Editor:** ele é um editor para escrever o arquivo OpenAPI

- **Swagger Codegen:** ele consegue gerar código  a partir da documentação

Por exemplo:

- cliente Python
- cliente Java
- cliente C#
- servidor Node
- servidor Spring

## Documentação Automática

Em alguns frameworks, a documentação é gerada de forma automática, como no **FastAPI**.

No Flask isso também é possível usando bibliotecas como **Flask-Smorest**, **Flask-RESTX** ou **APIFlask**, mas exige um pouco mais de configuração.

