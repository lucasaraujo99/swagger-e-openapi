# Paths

A seção **Paths** contém a documentação dos endpoints da API. É nela que são definidos os caminhos (rotas), os métodos HTTP disponíveis, os parâmetros, o corpo das requisições e as respostas retornadas.

Exemplo:

```yaml
paths:
  /especialidades:
    get:
      ...
    post:
      ...

  /especialidades/{id}:
    get:
      ...
```

Cada endpoint é organizado da seguinte forma:

```
paths
│
├── rota
│   ├── método HTTP
│   │   ├── parâmetros
│   │   ├── corpo da requisição
│   │   └── respostas
```

> **OBS:** Antes da seção `paths` normalmente existe a seção `servers`, responsável por informar onde a API está hospedada.

---

# Servers

Define os servidores onde a API está disponível.

```yaml
servers:
  - url: https://api.exemplo.com
    description: API de Produção
```

O Swagger UI utiliza essa URL para executar as requisições através do botão **Try it out**.

É possível documentar mais de um servidor.

```yaml
servers:
  - url: https://dev.api.com
    description: Desenvolvimento

  - url: https://api.com
    description: Produção
```

---

# Paths

Agrupa todos os endpoints da API.

```yaml
paths:
```

Cada chave representa uma rota.

```yaml
paths:
  /especialidades:
```

Nesse exemplo, a rota documentada é:

```
/especialidades
```

Uma mesma rota pode possuir diversos métodos HTTP.

```yaml
/especialidades:
  get:
  post:
  put:
  delete:
```

---

# Métodos HTTP

Cada operação da API é documentada dentro da rota correspondente.

Exemplo:

```yaml
/especialidades:
  get:
```

```yaml
/especialidades:
  post:
```

Os métodos mais comuns são:

* GET
* POST
* PUT
* PATCH
* DELETE

---

# Summary

Descrição resumida da operação.

```yaml
get:
  summary: Recupera todas as especialidades
```

Esse texto normalmente aparece como título da operação no Swagger UI.

---

# Responses

Documenta todas as respostas possíveis da operação.

```yaml
responses:
```

Cada resposta é identificada pelo código HTTP.

```yaml
responses:
  200:
```

Também podem ser documentados outros códigos.

```yaml
responses:
  201:
  400:
  401:
  404:
  500:
```

---

## Description

Descrição da resposta.

```yaml
responses:
  200:
    description: Sucesso
```

---

## Content

Define o tipo de conteúdo retornado.

```yaml
content:
  application/json:
```

Os tipos mais comuns são:

* application/json
* text/plain
* application/xml
* image/png

---

## Schema

Define o formato do objeto retornado.

```yaml
schema:
  type: object
```

Nesse caso, a resposta será um objeto JSON.

---

## Properties

Define os atributos do objeto.

```yaml
properties:
  id:
    type: integer

  descricao:
    type: string
```

Resposta esperada:

```json
{
    "id": 1,
    "descricao": "Cardiologia"
}
```

---

# Request Body

Documenta o corpo da requisição.

Normalmente utilizado em operações como POST, PUT e PATCH.

```yaml
requestBody:
  content:
    application/json:
      schema:
        type: object
        properties:
          descricao:
            type: string
```

Nesse exemplo, o cliente deve enviar:

```json
{
    "descricao": "Cardiologia"
}
```

---

# Parameters

Documenta os parâmetros utilizados pela operação.

Exemplo:

```yaml
/especialidades/{id}:
```

O trecho entre chaves representa um parâmetro da rota.

```
/especialidades/1

/especialidades/2

/especialidades/10
```

Todos correspondem ao endpoint:

```
/especialidades/{id}
```

A documentação do parâmetro é feita através da seção `parameters`.

```yaml
parameters:
  - name: id
    in: path
    required: true
    schema:
      type: integer
```

## name

Nome do parâmetro.

```yaml
name: id
```

---

## in

Indica onde o parâmetro está localizado.

```yaml
in: path
```

Os locais mais comuns são:

| Valor    | Descrição                                |
| -------- | ---------------------------------------- |
| `path`   | Faz parte da URL.                        |
| `query`  | Faz parte da query string (`?pagina=1`). |
| `header` | Enviado no cabeçalho HTTP.               |
| `cookie` | Enviado através de cookies.              |

---

## required

Indica se o parâmetro é obrigatório.

```yaml
required: true
```

---

## schema

Define o tipo do parâmetro.

```yaml
schema:
  type: integer
```

---

# Example

Pode ser utilizado para fornecer um exemplo de resposta.

```yaml
404:
  description: Especialidade não encontrada
  content:
    application/json:
      example: "Not Found"
```

Ao invés de definir toda a estrutura do objeto, o Swagger exibirá apenas esse exemplo.

> **OBS:** Em APIs REST é comum que erros retornem um objeto JSON ao invés de apenas uma string.

Exemplo:

```json
{
    "message": "Especialidade não encontrada"
}
```

---

# Estrutura geral de um endpoint

```yaml
paths:
  /especialidades:

    get:
      summary: Recupera todas as especialidades

      responses:
        200:
          description: Sucesso

    post:
      summary: Cria uma especialidade

      requestBody:
        ...

      responses:
        201:
          description: Criado com sucesso
```

---

# Resumo

| Campo                             | Função                               |
| --------------------------------- | ------------------------------------ |
| `servers`                         | Define os servidores da API.         |
| `paths`                           | Agrupa todos os endpoints.           |
| `get`, `post`, `put`, `delete`... | Documentam cada operação HTTP.       |
| `summary`                         | Descrição resumida da operação.      |
| `parameters`                      | Documenta os parâmetros da operação. |
| `requestBody`                     | Documenta o corpo da requisição.     |
| `responses`                       | Documenta as respostas possíveis.    |
| `description`                     | Descrição da resposta.               |
| `content`                         | Tipo do conteúdo retornado.          |
| `schema`                          | Estrutura dos dados.                 |
| `properties`                      | Campos do objeto.                    |
| `example`                         | Exemplo de requisição ou resposta.   |
