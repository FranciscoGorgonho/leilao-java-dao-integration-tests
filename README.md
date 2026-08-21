# Leilão — Testes de Integração de SQL e DAOs (Java)

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

Aplicação **Spring Boot** de leilão (`leilao`) com camada de persistência em **JPA** e testes de **integração** para os DAOs (`LeilaoDao`, `UsuarioDao`, `LanceDao`), validando as queries SQL diretamente contra um banco de dados de teste.

Desenvolvido no curso *Teste de Integração: Testes de SQL e DAOs automatizados em Java* (Alura).

## Cobertura de testes

- `LeilaoDaoTest` — persistência e consultas de leilões (ex.: leilões não usados, por período, por usuário)
- `UsuarioDaoTest` — persistência e consultas de usuários

## Como executar

```bash
mvn test
```

## Stack

- Java 8 + Spring Boot 2.3
- Spring Data JPA / Hibernate
- Thymeleaf + Spring Security (camada web)
- H2 (banco de dados em memória para os testes de integração via JPA/SQL)
