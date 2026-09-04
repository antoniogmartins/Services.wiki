# Arquitetura do Projeto

A arquitetura foi organizada de acordo com a responsabilidade de cada componente.

## Camadas

### Config

Responsável pelas configurações utilizadas pelos testes.

Exemplo:

```text
Config/
├── BaseTest.java
└── RequestConfig.java
```

### Client

Responsável pelas chamadas HTTP.

```text
Client/
├── atualizarRecurso.java
├── buscarRecurso.java
├── criarRecurso.java
├── deletarRecurso.java
├── filtrarRecursos.java
├── listarhierarquiaRecursos.java
└── listartodosRecursos.java
```

### DTO Request

Representa os objetos enviados para a API.

```text
DTO/
└── Request/
    ├── CriarRecursoDTO.java
    └── AtualizarRecursoDTO.java
```

### DTO Response

Representa os objetos recebidos da API.

```text
DTO/
└── Response/
    ├── RecursoResponseDTO.java
    └── ComentarioResponseDTO.java
```

### Tests

Contém os testes automatizados.

```text
Tests/
├── atualizarRecursoTest.java
├── buscarRecursoTest.java
├── criarRecursoTest.java
├── deletarRecursoTest.java
├── fIltrarRecursosTest.java
├── listarhierarquiaRecursosTest.java
└── listartodosRecursosTest.java
```

### Utils

Contém funcionalidades reutilizáveis.

```text
Utils/
└── TestDataReader.java
```

### Validator

Responsável pelas validações reutilizáveis.

```text
Validator/
└── validacoes.java
```

## Princípio

A regra principal é:

> O Test deve validar o comportamento. O Client deve executar a chamada HTTP. O DTO deve representar os dados.

Isso reduz o acoplamento entre as partes da aplicação.
