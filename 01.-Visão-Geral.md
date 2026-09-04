# Visão Geral

O RestAssured01 é um projeto de automação de testes de API desenvolvido em Java.

A proposta é demonstrar como estruturar uma solução de automação de APIs de maneira organizada, reutilizável e preparada para crescimento.

A implementação evita concentrar toda a lógica dentro das classes de teste.

Em vez disso, as responsabilidades são distribuídas entre diferentes componentes.

## Fluxo

```text
CSV
 ↓
TestDataReader
 ↓
ParameterizedTest
 ↓
DTO Request
 ↓
Client
 ↓
RequestConfig
 ↓
API
 ↓
Response
 ↓
DTO Response
 ↓
Validações
 ↓
JUnit Assertions
```

## Benefícios

Essa abordagem facilita:

* manutenção;
* reutilização;
* leitura do código;
* inclusão de novos cenários;
* alteração da configuração HTTP;
* manutenção dos dados de teste;
* evolução da arquitetura.
