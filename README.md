# fintech-starter

Spring Boot 4.0 starter for fintech services, backed by MongoDB. Ships with an
`Account` / `Transaction` domain, validation, RFC 7807 error responses,
actuator health checks, and OpenAPI docs.

## Stack

- Java 21, Spring Boot 4.0 (Spring MVC, blocking)
- Spring Data MongoDB
- Bean Validation (jakarta.validation)
- springdoc-openapi (Swagger UI)
- Spring Boot Actuator
- Testcontainers (MongoDB) for integration tests

## Prerequisites

- JDK 21+
- Maven 3.9+
- A running MongoDB instance (or Docker, for tests via Testcontainers)

## Run locally

Start MongoDB (skip if you already have one):

```bash
docker run -d --name fintech-mongo -p 27017:27017 mongo:7.0
```

Run the app:

```bash
./mvnw spring-boot:run
```

The app connects to `mongodb://localhost:27017/fintech_starter` by default.
Override with the `MONGODB_URI` environment variable.

## API

Base path: `/api/v1`

| Method | Path                                | Description                  |
|--------|--------------------------------------|-------------------------------|
| POST   | `/accounts`                          | Create an account             |
| GET    | `/accounts/{id}`                     | Get an account by id          |
| GET    | `/accounts`                          | List accounts (paginated)     |
| POST   | `/accounts/{id}/deposit`             | Deposit funds                 |
| POST   | `/accounts/{id}/withdraw`            | Withdraw funds                |
| GET    | `/accounts/{accountId}/transactions` | List transactions for account |
| GET    | `/transactions/{id}`                 | Get a transaction by id       |

Swagger UI: `http://localhost:8080/swagger-ui.html`
Health check: `http://localhost:8080/actuator/health`

### Example

```bash
curl -X POST http://localhost:8080/api/v1/accounts \
  -H "Content-Type: application/json" \
  -d '{"ownerName":"Ada Lovelace","accountType":"SAVINGS","initialBalance":100,"currency":"USD"}'
```

## Tests

Integration tests spin up a real MongoDB via Testcontainers, so Docker must
be running:

```bash
./mvnw test
```

## Project layout

```
src/main/java/com/fintech/starter/
  config/       Mongo auditing config
  domain/       MongoDB documents and enums
  repository/   Spring Data MongoDB repositories
  service/      Business logic
  controller/   REST endpoints
  dto/          Request/response records
  exception/    Domain exceptions + global RFC 7807 handler
```

## Next steps

This starter intentionally ships without authentication. For a production
service, add Spring Security (e.g. JWT or OAuth2 resource server), request
auditing/idempotency keys for money-movement endpoints, and a proper
distributed-transaction or saga strategy if transfers span services.
