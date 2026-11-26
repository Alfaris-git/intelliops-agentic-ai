# IntelliOps — Agentic AI Incident Management

Portfolio MVP built with Java 17, Spring Boot, Spring AI, PostgreSQL and React.

## Run locally
Requirements: Java 17, Maven 3.9+, Node 20+, Docker.

1. Copy `.env.example` to `.env`.
2. Run `docker compose up --build`.
3. Open http://localhost:5173 (frontend), http://localhost:8080 (backend).
4. Health check: http://localhost:8080/actuator/health.

AI investigation is optional. Set `AI_ENABLED=true` and provide `OPENAI_API_KEY` in `.env` to enable Spring AI tool calling. Without it, the backend uses a deterministic log-based fallback.

## API
- `POST /api/incidents` create incident
- `GET /api/incidents` list incidents
- `GET /api/incidents/{id}` incident detail
- `PATCH /api/incidents/{id}/status` update status
- `POST /api/logs` ingest log
- `GET /api/logs?serviceName=order-service` list logs
- `POST /api/incidents/{id}/investigate` run investigation

## Sample payloads
Incident:
`{"title":"Order API HTTP 500","serviceName":"order-service","severity":"CRITICAL","description":"Database pool saturation"}`

Log:
`{"serviceName":"order-service","level":"ERROR","message":"Connection pool timeout","timestamp":"2026-01-15T10:15:30"}`

## Important
This is a portfolio MVP scaffold, not a production-ready incident response product. AI output is advisory; no remediation is executed. Tools are read-only. Add authentication, authorization, migrations, rate limiting, secrets management, privacy controls and robust evaluation before production use. Never commit API keys or real customer logs.
