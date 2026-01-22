# my-crud-platform (monorepo)

## Stack
- Backend: Java 21 + Spring Boot + Maven + PostgreSQL
- Frontend: Angular (pending scaffold)
- CI: GitHub Actions

## Workflow (team-like)
- `main` protected: all changes via PR.
- Branch naming:
  - feature/<topic>
  - fix/<topic>
  - chore/<topic>
- Commits (Conventional Commits):
  - feat:, fix:, test:, docs:, chore:

## Run PostgreSQL (Docker)
cd docker
docker compose up -d

## Run backend
cd backend
mvn clean spring-boot:run

Swagger UI: http://localhost:8080/swagger-ui.html
