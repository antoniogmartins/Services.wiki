# RestAssured01 — Automação de Testes de API

Bem-vindo à documentação técnica do projeto **RestAssured01**.

Este projeto foi desenvolvido com o objetivo de construir uma solução de **automação de testes de APIs REST utilizando Java + REST Assured + JUnit 5**, aplicando conceitos de arquitetura, reutilização de código, Data Driven Testing, DTOs, validações e preparação para execução em CI/CD.

## Objetivos

* Automatizar testes de APIs REST;
* Aplicar Java na construção de uma solução de testes;
* Utilizar REST Assured para comunicação com APIs;
* Utilizar JUnit 5 para execução dos testes;
* Implementar testes parametrizados;
* Utilizar arquivos CSV como fonte de dados;
* Aplicar Request DTOs e Response DTOs;
* Centralizar configurações HTTP;
* Separar responsabilidades entre testes, clients, DTOs e utilitários;
* Criar uma estrutura preparada para evolução;
* Integrar os testes ao processo de CI/CD;
* Complementar os testes funcionais com testes de performance utilizando K6;
* Gerar informações para acompanhamento dos resultados e dashboards.

## API utilizada

O projeto utiliza a API pública **JSONPlaceholder** como ambiente de estudo e automação.

Os cenários implementados contemplam operações sobre recursos `/posts` e seus comentários.

## Escopo atual

O projeto possui automação para:

* Criar recurso — POST;
* Buscar recurso — GET;
* Atualizar recurso — PUT;
* Deletar recurso — DELETE;
* Filtrar recursos — GET + Query Parameter;
* Listar todos os recursos — GET;
* Consultar comentários relacionados — GET + Path Parameter.

## Arquitetura

A solução utiliza uma separação entre:

```text
Tests
   ↓
Clients
   ↓
RequestConfig
   ↓
API

Tests
   ↓
DTOs
   ↓
Validações
   ↓
Assertions
```

Os dados de teste são mantidos separadamente em arquivos CSV.

## Principais conceitos aplicados

* REST Assured;
* Java;
* JUnit 5;
* Maven;
* HTTP;
* REST;
* JSON;
* DTO;
* JsonPath;
* Data Driven Testing;
* Parameterized Tests;
* Stream API;
* Lambda Expressions;
* Encapsulamento;
* Separação de responsabilidades;
* Reutilização de código;
* CI/CD;
* K6;
* Dashboards.

## Status

Projeto em evolução contínua, utilizado como laboratório prático para desenvolvimento de competências em **QA Automation / API Automation / SDET**.

