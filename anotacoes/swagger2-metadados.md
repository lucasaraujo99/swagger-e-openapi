# Estrutura inicial do documento OpenAPI

Todo documento OpenAPI começa com uma seção de metadados. Ela contém informações gerais sobre a API, como nome, versão, contato e licença.

Exemplo:

```yaml
openapi: 3.0.1

info:
  title: API de Consultório
  description: API para controlar médicos e suas especialidades.
  version: 1.0.0

externalDocs:
  description: Documentação complementar
  url: https://exemplo.com
```

## openapi

Define a versão da especificação OpenAPI utilizada pelo documento.

```yaml
openapi: 3.0.1
```

**OBS:** Não representa a versão da API, e sim da especificação OpenAPI.

---

## info

Objeto **obrigatório** que reúne os metadados da API.

### title

Nome da API.

```yaml
info:
  title: API de Consultório
```

É o título exibido na documentação.

---

### version

Versão da API documentada.

```yaml
info:
  version: 1.0.0
```

Pode seguir qualquer estratégia de versionamento (ex.: `1.0.0`, `2.3.1`, etc.).

**OBS:** Não confundir com o campo `openapi`.

---

### description

Descrição da API.

```yaml
info:
  description: API responsável pelo gerenciamento do consultório.
```

Aceita Markdown.

---

### termsOfService

URL dos termos de uso da API.

```yaml
info:
  termsOfService: https://empresa.com/terms
```

Normalmente utilizado em APIs públicas.

---

### contact

Informações de contato da equipe responsável.

```yaml
info:
  contact:
    name: Equipe Backend
    email: backend@empresa.com
    url: https://empresa.com
```

Todos os campos são opcionais.

---

### license

Licença da API.

```yaml
info:
  license:
    name: MIT
    url: https://opensource.org/licenses/MIT
```

Geralmente utilizada em APIs públicas ou projetos Open Source.

---

## externalDocs

Permite adicionar um link para uma documentação complementar.

```yaml
externalDocs:
  description: Guia completo da API
  url: https://empresa.com/docs
```

Pode ser utilizada para direcionar o usuário para manuais, guias ou outras documentações que não fazem parte do OpenAPI.

---

## Estrutura mínima

Um documento OpenAPI válido precisa, no mínimo, conter:

```yaml
openapi: 3.0.1

info:
  title: Minha API
  version: 1.0.0
```

## Resumo

| Campo  | Obrigatório | Descrição |
|--------|:-----------:|-----------|
| `openapi` | ✅ | Versão da especificação OpenAPI. |
| `info` | ✅ | Agrupa os metadados da API. |
| `title` | ✅ | Nome da API. |
| `version` | ✅ | Versão da API documentada. |
| `description` | ❌ | Descrição da API. |
| `termsOfService` | ❌ | Link para os termos de uso. |
| `contact` | ❌ | Informações de contato. |
| `license` | ❌ | Licença da API. |
| `externalDocs` | ❌ | Link para documentação complementar. |