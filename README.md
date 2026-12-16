# Flowstate · Enterprise Task & Workflow Management

A full stack project workflow app with Spring Boot 3 / Java 17, PostgreSQL, JWT authentication, and React/Vite.

## Start with Docker

1. Copy `.env.example` to `.env`, then set a strong database password and JWT secret.
2. Run `docker compose up --build`.
3. Open [http://localhost:5173](http://localhost:5173); the API is at port 8080 and Swagger UI at `/swagger-ui/index.html`.

## Local development

Start PostgreSQL with database `workflow`, user `workflow`, password `workflow`; run `cd backend && mvn spring-boot:run` and `cd frontend && npm install && npm run dev`. Configure `DB_URL`, `DB_USER`, `DB_PASSWORD`, and `JWT_SECRET` as needed.

## API overview

All routes use `/api/v1`. Register/login/refresh are under `/auth`. Workspaces and boards provide listing and creation. Board task listing supports `status`, `priority`, `assigneeId`, `keyword`, and standard Spring pagination/sort parameters (`page`, `size`, `sort`). Tasks support creation, update, and delete. Comments are available under `/tasks/{id}/comments`.

Roles: `ADMIN`, `MANAGER`, and `MEMBER`; registration assigns `MEMBER` by default. Workspace/board creation and task deletion require elevated roles. Members can create tasks, edit tasks assigned to themselves, and add comments. JWT access tokens expire after one hour. Refresh token endpoint accepts `refreshToken`.

## Demo users

The first registered account is a member. For production, provision administrator and manager accounts through a trusted administrative process. Never use the development default secrets in production.

## Build

Backend: `cd backend && mvn test`. Frontend: `cd frontend && npm install && npm run build`.
