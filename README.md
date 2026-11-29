# ms-disponibilidade

API de disponibilidade dos docentes e interesse em disciplinas do TED da 2ª unidade, grupo 03.

- Serviço: `ms-disponibilidade`, porta `8086`.
- Banco: PostgreSQL, `disponibilidade_db`, porta externa `5446`.
- Java 25, Spring Boot 4.1.2 e Spring Cloud 2025.1.4.

A grade do colaborador pertence ao `ms-grade-horarios`, porta `8085`, em outro repositório. O Gateway valida docentes e disciplinas e envia a grade ativa para esta API. O serviço mantém apenas seu próprio banco e suas regras de negócio.

## Estrutura

O código fica em `src/main/java/disponibilidade`, dividido em `controller`, `dto`, `entity`, `enums`, `exception`, `repository` e `service`. A configuração fica em `src/main/resources/application.yaml` e os testes em `src/test`.

## Executar com Docker

Abra o Docker Desktop. Na primeira execução, copie `.env.example` para `.env`. Depois, na raiz do projeto:

```shell
docker compose up --build -d
docker compose logs -f api
```

O Compose compila e testa o projeto, inicia o PostgreSQL e sobe a API depois que o banco fica disponível.

O Eureka deve estar rodando na porta `8761`. Para testar a API isoladamente, defina `EUREKA_ENABLED=false` no `.env`.

Para parar a aplicação e o banco:

```shell
docker compose stop
```

## Configuração

| Variável | Padrão |
| --- | --- |
| `SERVER_PORT` | `8086` |
| `DB_PORT` | `5446` |
| `DB_NAME` | `disponibilidade_db` |
| `DB_USERNAME` | `postgres` |
| `DB_PASSWORD` | `postgres` |
| `EUREKA_ENABLED` | `true` |
| `EUREKA_URL` | `http://localhost:8761/eureka/` |
| `EUREKA_DOCKER_URL` | `http://host.docker.internal:8761/eureka/` |
| `EUREKA_DOCKER_HOSTNAME` | `localhost` |

No Docker, a API acessa o banco em `postgres:5432` e o servidor Eureka por `EUREKA_DOCKER_URL`. Ela se registra como `ms-disponibilidade`, anunciando a porta publicada em `SERVER_PORT`.

O hostname anunciado é `localhost` para um Gateway executado na máquina. Se o Gateway também estiver em Docker, use `EUREKA_DOCKER_HOSTNAME=host.docker.internal` e recrie a API com `docker compose up -d api`.

## Executar localmente

É necessário ter o JDK 25 instalado. Se a API estiver rodando no Docker, pare esse serviço antes de usar a mesma porta:

```shell
docker compose stop api
docker compose up -d postgres
.\mvnw.cmd spring-boot:run
```

O Maven e a IDE não leem o `.env` automaticamente. Para alterar a configuração local, defina as variáveis no terminal ou na IDE. No Linux ou macOS, use `./mvnw` no lugar de `.\mvnw.cmd`.

## Endpoints

| Método | Caminho | Operação |
| --- | --- | --- |
| POST | `/api/horarios-usuario` | Cadastrar disponibilidade |
| GET | `/api/horarios-usuario` | Listar por semestre, docente e status |
| GET | `/api/horarios-usuario/{id}` | Buscar disponibilidade |
| PATCH | `/api/horarios-usuario/{id}/inativar` | Inativar disponibilidade |
| POST | `/api/interesses-disciplinas` | Cadastrar interesse |
| GET | `/api/interesses-disciplinas` | Listar por semestre e docente |

O arquivo `requests.http` contém exemplos para testar a API. Também é possível usar Postman ou Insomnia.

Os cadastros retornam `201`. Os erros usam `ProblemDetail`: `400` para dados inválidos, `404` para recursos não encontrados e `409` para regras de negócio.

## Regras de negócio

- O horário de início deve ser anterior ao de fim.
- A disponibilidade deve caber em um horário ativo da grade do mesmo dia e semestre, recebido em `gradeAtiva`.
- Não pode haver disponibilidade ativa repetida para o mesmo docente, dia, intervalo e semestre.
- O docente não pode repetir o interesse na mesma disciplina e semestre.
- A prioridade deve estar entre 1 e 5, sendo 1 a maior prioridade.
- As disponibilidades são ordenadas por dia da semana e horário. Os interesses são ordenados por prioridade.

## Testes automatizados

```shell
.\mvnw.cmd verify
```

Os testes usam H2 em memória e não precisam de PostgreSQL nem de Eureka. O JAR é gerado em `target/`.
