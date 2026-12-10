# API de Cadastro e Segurança de Usuários

API backend em Java com Spring Boot para cadastro de usuários, com Spring Security, JWT (parcial, ver limitações) e banco H2 em memória para desenvolvimento e prototipagem.

## O que o projeto faz

- Cadastro de usuário com `username` e `password` via `POST /api/users`.
- Persistência com Spring Data JPA na tabela `users`.
- Estrutura em camadas (Controller, Service, Repository) com DTOs separando o tráfego externo do modelo de domínio.
- Console web do H2 para inspecionar as tabelas durante o desenvolvimento.

## Stack

- Java 17
- Spring Boot 4.0.5 (Web MVC, Data JPA, Security, Validation)
- Spring Security
- H2 Database (em memória)
- JJWT 0.11.5 (geração e leitura de tokens JWT)
- Lombok
- Maven (com wrapper `mvnw`)

## Banco de dados

O projeto usa **H2 em memória** (`jdbc:h2:mem:meubanco`, usuário `sa`, senha vazia, `ddl-auto=update`). Os dados são perdidos ao reiniciar a aplicação. Por isso **não há `docker-compose.yml` com banco** neste repositório: não há banco externo a subir.

O console do H2 fica disponível em `http://localhost:8080/h2-console` com a aplicação rodando.

## Pré-requisitos

- JDK 17
- Maven 3.9+ (ou o wrapper `./mvnw`)

## Como rodar

### Local

```bash
./mvnw spring-boot:run
```

A API fica disponível em `http://localhost:8080`.

### Com Docker

```bash
docker build -t api-usuario-autenticacao .
docker run -p 8080:8080 api-usuario-autenticacao
```

## Endpoints

Base: `http://localhost:8080`

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| POST | `/api/users` | Cria um usuário (201). Corpo: `username`, `password` |

Exemplo de corpo (POST `/api/users`):

```json
{
  "username": "marcos",
  "password": "123456"
}
```

## Testes

```bash
./mvnw test
```

Hoje o projeto conta apenas com o teste padrão de contexto do Spring Boot (`DemoApplicationTests.contextLoads`). Não há testes de regra de negócio, de controller ou de integração.

## Integração contínua

O workflow de CI (`.github/workflows/ci.yml`) roda `mvn -B test` com JDK 17 a cada push e pull request para a `main`. O conteúdo do workflow está no corpo do PR de organização, pois ele precisa ser adicionado pela interface web do GitHub.

## Limitações conhecidas

- **O projeto não compila no estado atual:** o método de listagem (`@GetMapping`) em `AuthController` está aninhado dentro do método de criação e referencia um repositório não declarado. É preciso corrigir o controller antes que o build e o CI passem. Nenhum código foi alterado neste PR.
- **Autenticação JWT incompleta:** existem as classes `JwtUtil` (gera token de 1h) e `JwtFilter`, mas não há endpoint de login, o filtro não valida tokens e o `SecurityConfig` libera todas as rotas (`permitAll`). Na prática, hoje a API só faz o cadastro.
- **Senha sem criptografia:** a senha é salva como recebida, sem hash (não há `PasswordEncoder` configurado).

## Estrutura do projeto

```
src/main/java/com/example/LoginUsuario/
├── DemoApplication.java
├── config/      # SecurityConfig, JwtFilter
├── controller/  # AuthController (/api/users)
├── dto/         # UserRequestDTO, UserResponseDTO, LoginRequestDTO
├── model/       # User (tabela users)
├── repository/  # UserRepository (Spring Data JPA)
├── security/    # JwtUtil
└── service/     # UserService
src/main/resources/
└── application.properties  # H2 em memória, console em /h2-console
```
