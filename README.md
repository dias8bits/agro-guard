# Agro Guard

**API REST para gerenciamento de ocorrências agrícolas.**

Agro Guard é um projeto acadêmico desenvolvido com Java 21 e Spring Boot 4, com foco no gerenciamento de propriedades rurais, usuários, funcionários e ocorrências agrícolas.

## Tecnologias

- Java 21
- Spring Boot 4
- Spring Data JPA / Hibernate
- Spring Security
- JWT
- PostgreSQL
- MapStruct
- Lombok
- Maven
- Docker e Docker Compose
- Swagger / OpenAPI

## Funcionalidades

- API REST para gerenciamento de ocorrências agrícolas.
- Gerenciamento de usuários, propriedades, funcionários e ocorrências.
- Persistência e relacionamento entre entidades utilizando JPA/Hibernate.
- Autenticação e autorização com JWT.
- Controle de acesso baseado em papéis (Roles).
- Validação de dados com Jakarta Bean Validation.
- Mapeamento de objetos com MapStruct.
- Documentação da API com Swagger/OpenAPI.

## Segurança

A aplicação utiliza Spring Security com autenticação stateless.

- Autenticação baseada em JWT.
- Criptografia de senhas com BCrypt.
- Autorização baseada em papéis de usuário.
- Proteção de endpoints.

## Como executar

### Pré-requisitos

- Java 21+
- Maven
- Docker e Docker Compose

### 1. Clone o repositório

```bash
git clone https://github.com/dias8bits/agro-guard.git

cd agro-guard
```

### 2. Configure as variáveis de ambiente

Copie o arquivo de modelo:

```bash
cp .envTemplate .env
```

Configure as variáveis necessárias no arquivo `.env`, conforme a configuração do projeto.

### 3. Inicie o banco de dados

```bash
docker compose up -d
```

### 4. Execute a aplicação

**Linux / macOS**

```bash
./mvnw spring-boot:run
```

**Windows**

```bash
mvnw.cmd spring-boot:run
```

A API estará disponível em:

```text
http://localhost:8080
```

## Documentação da API

A documentação interativa está disponível através do Swagger UI:

```text
http://localhost:8080/swagger-ui/index.html
```

## Contexto do projeto

Projeto desenvolvido como parte de um trabalho acadêmico, aplicando conceitos de Programação Orientada a Objetos, Engenharia de Software, desenvolvimento de APIs REST, modelagem de banco de dados e segurança de aplicações Back-end.