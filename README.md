# Baozi Store - API REST

Trabalho de Desenvolvimento Web Back-End
Aluna: Tuany dos Santos - RU: 4962369
Curso: Análise e Desenvolvimento de Sistemas

## Tecnologias
- Java 17
- Spring Boot 3.3.4
- Spring Data JPA
- Banco H2 (em memória — não precisa instalar nada) ou MySQL
- Postman (para testes)

## Como executar

### Opção 1 — Usando o IntelliJ / Eclipse / VS Code
1. Abra a pasta do projeto na sua IDE.
2. Deixe a IDE baixar as dependências do Maven (`pom.xml`).
3. Rode a classe `BaoziStoreApplication.java`.
4. A API vai subir em: `http://localhost:8080`

### Opção 2 — Usando terminal (com Maven instalado)
```bash
mvn spring-boot:run
```

O banco H2 já vem configurado e funciona sem instalação — os dados ficam em memória (apagam quando você para a aplicação, então crie os registros de novo antes de tirar os prints).

Se preferir usar MySQL: abra `src/main/resources/application.properties`, comente as linhas do H2 e descomente as linhas do MySQL, ajustando usuário/senha.

## Endpoints disponíveis

### Cliente — `/clientes`
| Método | Endpoint | Descrição |
|---|---|---|
| POST | /clientes | Criar cliente |
| GET | /clientes | Listar todos |
| GET | /clientes/{id} | Buscar por ID |
| PUT | /clientes/{id} | Atualizar (opcional) |
| DELETE | /clientes/{id} | Apagar |

### Produto — `/produtos`
| Método | Endpoint | Descrição |
|---|---|---|
| POST | /produtos | Criar produto |
| GET | /produtos | Listar todos |
| GET | /produtos/{id} | Buscar por ID |
| PUT | /produtos/{id} | Atualizar (opcional) |
| DELETE | /produtos/{id} | Apagar |

### Pedido — `/pedidos`
| Método | Endpoint | Descrição |
|---|---|---|
| POST | /pedidos | Criar pedido |
| GET | /pedidos | Listar todos |
| GET | /pedidos/{id} | Buscar por ID |
| PUT | /pedidos/{id} | Atualizar (opcional) |
| DELETE | /pedidos/{id} | Apagar |

## Exemplos de JSON para testar no Postman

### 1. Criar Cliente
`POST http://localhost:8080/clientes`
```json
{
  "nome": "Tuany4962369",
  "clienteDesde": "2026-08-23"
}
```

### 2. Criar Produto
`POST http://localhost:8080/produtos`
```json
{
  "nome": "Baozi Tradicional",
  "preco": 8.50,
  "estoque": true
}
```

### 3. Criar Pedido
`POST http://localhost:8080/pedidos`
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 3
}
```
> Use o `id` retornado pelo cliente e pelo produto que você acabou de criar.

### 4. Listar todos (GET geral)
- `GET http://localhost:8080/clientes`
- `GET http://localhost:8080/produtos`
- `GET http://localhost:8080/pedidos`

### 5. Buscar por ID
- `GET http://localhost:8080/clientes/1`
- `GET http://localhost:8080/produtos/1`
- `GET http://localhost:8080/pedidos/1`

### 6. Apagar (DELETE)
- `DELETE http://localhost:8080/clientes/1`
- `DELETE http://localhost:8080/produtos/1`
- `DELETE http://localhost:8080/pedidos/1`

## Estrutura do projeto
```
src/main/java/com/baozistore/
├── BaoziStoreApplication.java
├── model/
│   ├── Cliente.java
│   ├── Produto.java
│   └── Pedido.java
├── repository/
│   ├── ClienteRepository.java
│   ├── ProdutoRepository.java
│   └── PedidoRepository.java
└── controller/
    ├── ClienteController.java
    ├── ProdutoController.java
    └── PedidoController.java
```
