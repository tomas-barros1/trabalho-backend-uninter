# trabalho-backend-uninter

API REST em Java com Spring Boot para gerenciamento de clientes, pedidos e produtos. Projeto acadêmico da UNINTER construído com Maven.

## Tecnologias
- Java
- Spring Boot
- Spring Data JPA
- Maven

## Modelo de domínio
- `Cliente` — `ClienteController`, `ClienteService`, `ClienteRepository`
- `Produto` — `ProdutoController`, `ProdutoService`, `ProdutoRepository`
- `Pedido` — `PedidoController`, `PedidoService`, `PedidoRepository`

## Como rodar
```bash
./mvnw spring-boot:run
```
Ou compile com `./mvnw clean package` e execute o JAR gerado.
