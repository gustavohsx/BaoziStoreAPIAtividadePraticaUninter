# Baozi Store API

API REST desenvolvida com Spring Boot para controle basico de clientes, produtos e pedidos da Baozi Store.

## Tecnologias

- Java 17+
- Spring Boot
- Spring Data JPA
- H2 Database
- Maven

## Endpoints

### Clientes

- `POST /clientes`
- `GET /clientes`
- `GET /clientes/{id}`
- `DELETE /clientes/{id}`

### Produtos

- `POST /produtos`
- `GET /produtos`
- `GET /produtos/{id}`
- `DELETE /produtos/{id}`

### Pedidos

- `POST /pedidos`
- `GET /pedidos`
- `GET /pedidos/{id}`
- `DELETE /pedidos/{id}`

## Console do banco

- URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:baozidb`
- Usuario: `sa`
- Senha: em branco
