# Estudos Spring — Validação
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Executando validações com o Spring 

# Passo a passo e pontuações importantes:

1 - PRIMEIRO CRIAR A TABELA, DEPOIS EFETUAR AS VALIDAÇÕES


2- NÃO PODE PRECEDER AS VALIDAÇÕES!!!!


   3 - Coluna encima de NotBlank (Precedência)

## O que pratiquei aqui
- Validação com `@NotBlank` e `@Valid` num CRUD de clientes
- `@ExceptionHandler` para devolver mensagens de erro de validação
- Camadas controller → service → repository

## Stack
- Java 11 · Spring Boot 2.7.2 · Spring Data JPA · PostgreSQL · Lombok · Maven

## Como rodar
Suba um PostgreSQL em `localhost:5432` com o banco `biblioteca` (usuário e senha em `src/main/resources/application.properties`) e rode:
```bash
./mvnw spring-boot:run
```
Para os testes: `./mvnw test`.

## Por onde começar a ler
- [`src/main/java/com/Cliente/Cliente/controller/ClienteController.java`](src/main/java/com/Cliente/Cliente/controller/ClienteController.java) — endpoints
- [`src/main/java/com/Cliente/Cliente/model/ClienteModel.java`](src/main/java/com/Cliente/Cliente/model/ClienteModel.java) — entidade com validações
- [`src/main/java/com/Cliente/Cliente/service/ClienteService.java`](src/main/java/com/Cliente/Cliente/service/ClienteService.java) — regras

## O que eu faria diferente hoje
- Cobrir com testes JUnit 5 + Mockito (e Testcontainers para o banco), em vez de testar só chamando a API na mão.
- Usar DTOs com `record` e não expor a entidade JPA direto na API.
