# Velora

Velora is a starter workspace for a Java 21 / Spring Boot 4.2 microservice backend and an Angular 22 standalone frontend.

## Services

| Service | Port | Purpose |
| --- | ---: | --- |
| Eureka Server | 8761 | Service discovery |
| API Gateway | 8080 | Gateway routes and local frontend CORS |
| Core Service | 8081 | Commerce API skeleton |
| AI Service | 8082 | AI and pgvector skeleton |

## Prerequisites

- JDK 21 or newer with Java 21 compilation support
- Maven 3.9+
- Node.js 22.22.3+ and npm
- PostgreSQL with the `vector` extension available for the AI database

## Configuration

Copy `.env.example` to `.env` and provide local database, mail, OpenAI, and Razorpay values as needed. The application YAML reads secrets from environment variables. Create the `velora_core_db` and `velora_ai_db` databases before running services. Apply `database/ai-setup.sql` to the AI database to enable pgvector.

## Build

Run `mvn clean package` from each directory under `backend/`. In `frontend/velora-angular/`, run `npm install` followed by `ng build`.

This repository intentionally contains structural stubs only; domain behavior is not implemented.
