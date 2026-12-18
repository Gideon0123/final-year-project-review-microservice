# final-year-project-review-microservice

Review Service for the Final Year Project distributed system. This Spring Boot service stores and manages reviews for projects, integrates with the project's Config Server and Eureka Discovery, calls other services (research-service, auth-service) via Feign, publishes events via AMQP for the notification service, and stores any large binary attachments in MinIO.

What this README covers
- project purpose and design assumptions
- technology stack and important dependencies (from pom)
- how the repo is organized (REVIEW-SERVICE)
- exact build & run commands (uses the included mvnw)
- configuration (application.yml / env vars) required to integrate with the rest of the system
- API contract (endpoints, request/response examples)
- data model (uses numeric auto-generated IDs — )

---

## Purpose

The Review microservice provides CRUD and query operations for reviews of final-year projects and emits events so downstream services (notification, grading, dashboards) can react. It is intended to be run as one service in a distributed Spring Cloud environment alongside:

- final-year-eureka-discovery-server (service discovery)
- final-year-project-config-server (centralized configuration)
- final-year-project-api-gateway (edge routing)
- final-year-project-auth-microservice (authentication/authorization)
- final-year-project-research-service (project metadata)
- final-year-project-notification-microservice (notifications)

This repo contains a single Spring Boot module (REVIEW-SERVICE) that is preconfigured to integrate with the above ecosystem.

### Stack
- Language: Java 21
- Framework: Spring Boot 4.1.0, Spring Cloud (2025.1.2)
- Notable libraries (from pom.xml):
  - Spring Boot Starters: webmvc, data-jpa, security, validation, actuator
  - Spring Cloud: config, loadbalancer, Netflix Eureka client, OpenFeign
  - Messaging: spring-boot-starter-amqp (RabbitMQ / AMQP)
  - Storage: MinIO client (minio)
  - Mapping: MapStruct; Lombok (and lombok-mapstruct-binding)
  - Database: MySQL Connector (runtime)

---

## How the repository is organized

Top-level (important entries)
```
README.md
REVIEW-SERVICE/
  mvnw, mvnw.cmd, .mvn/
  pom.xml                # Maven build + dependency versions (Java 21, Spring Boot 4.1.0)
  src/
    main/
      java/               # application sources (controllers, services, repositories, config)
      resources/          # application.yml, static templates, etc.
  .gitignore
  .gitattributes
```

How it fits together (runtime shape)
- The app starts as a typical Spring Boot web app (`spring-boot:run` or jar).
- It registers with Eureka (so the gateway and other services can discover it).
- It loads config from the Config Server (via spring-cloud-config).
- It exposes a REST API under `/api/reviews` for operations.
- It persists reviews in a MySQL database using Spring Data JPA.
- It can call other services (research-service for project details, auth-service for user identity) via Feign clients.
- It publishes domain events (review.created/updated/deleted) to AMQP so the notification-service or other consumers can react.
- It uses MinIO for file storage when review attachments are needed.

---

## How to build & run (shortest path)

From the repo root:
```bash
# Build (uses wrapper included at REVIEW-SERVICE/mvnw)
cd REVIEW-SERVICE
./mvnw -DskipTests package
# or run directly in dev
./mvnw spring-boot:run
```

If you prefer to build a jar and run it:
```bash
./mvnw -DskipTests package
java -jar target/*.jar
```

Run tests:
```bash
./mvnw test
```

Note: the project uses Java 21 — ensure your environment has a matching JDK.

---

## Required configuration / environment variables

The service expects environment variables or application.yml properties typically provided by the Config Server or container environment. Minimal set to run locally (replace secrets):

- Spring app identity
  - SPRING_APPLICATION_NAME=review-service

- Config Server (if used)
  - SPRING_CLOUD_CONFIG_URI=http://config-server:8888

- Eureka (service discovery)
  - EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/

- Database (MySQL)
  - SPRING_DATASOURCE_URL=jdbc:mysql://db:3306/reviews
  - SPRING_DATASOURCE_USERNAME=youruser
  - SPRING_DATASOURCE_PASSWORD=yourpass
  - SPRING_JPA_HIBERNATE_DDL_AUTO=update (or validate in prod)

- AMQP / RabbitMQ
  - SPRING_RABBITMQ_HOST=rabbitmq
  - SPRING_RABBITMQ_PORT=yourPort
  - SPRING_RABBITMQ_USERNAME=guest
  - SPRING_RABBITMQ_PASSWORD=guest

- MinIO (optional for attachments)
  - MINIO_ENDPOINT=http://minio:9000
  - MINIO_ACCESS_KEY=yourAccessKey
  - MINIO_SECRET_KEY=yourPassword
  - MINIO_BUCKET=review-attachments

- Feign/Service endpoint overrides (if not using discovery)
  - RESEARCH_SERVICE_BASEURL=http://research-service:8082
  - AUTH_SERVICE_BASEURL=http://auth-service:8081

Actuator endpoints (if enabled) are available under `/actuator` (e.g., `/actuator/health`).

Example minimal application.yml (local dev)
```yaml
spring:
  application:
    name: review-service
  datasource:
    url: ${SPRING_DATASOURCE_URL:jdbc:mysql://localhost:3306/reviews}
    username: ${SPRING_DATASOURCE_USERNAME:root}
    password: ${SPRING_DATASOURCE_PASSWORD:changeme}
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false

eureka:
  client:
    service-url:
      defaultZone: ${EUREKA_CLIENT_SERVICEURL_DEFAULTZONE:http://localhost:8761/eureka/}
spring:
  cloud:
    config:
      uri: ${SPRING_CLOUD_CONFIG_URI:http://localhost:8888}
```

---

## API (suggested endpoints — adjust to your actual controllers)

Base path: /api/reviews

- Create review
  - POST /api/reviews
  - Request:
    ```json
    {
      "projectId": 123,         // numeric id referencing project (note: not UUID)
      "reviewerId": 456,        // numeric user id (or external id)
      "rating": 4,
      "comments": "Good work",
      "status": "PUBLISHED"
    }
    ```
  - Response: 201 Created, body: created review (with generated numeric id)

- Get review by id
  - GET /api/reviews/{id}  -> 200 OK

- List reviews (paginated)
  - GET /api/reviews?page=0&size=20
  - Filters: ?reviewId=123, ?reviewerId=456, ?status=PUBLISHED

- Update review
  - PUT /api/reviews/{id}  -> 200 OK

- Partial update
  - PATCH /api/reviews/{id} -> 200 OK

- Delete review
  - DELETE /api/reviews/{id} -> 204 No Content

- Health
  - GET /actuator/health

Authorization
- The project includes spring-boot-starter-security. In the integrated system, the API gateway + auth-service handle user authentication. If run standalone, add a local dev security configuration or disable security for local testing.

Error model
- Use standard problem/json or a concise error JSON with fields: timestamp, status, error, message, path.

---

## Data model (observed & recommended)

This project uses numeric auto-generated IDs (not UUIDs) — align with the rest of your services that use numeric primary keys.

Recommended Review entity shape:
- id: Long (auto-generated)
- researchId: Long (FK or external reference to research-service)
- reviewerId: Long (external user id)
- rating: Integer (1–5)
- comments: String (text)
- attachments: List<String> (MinIO object keys) — optional
- status: String / enum: DRAFT | PUBLISHED | ARCHIVED
- createdAt: Timestamp
- updatedAt: Timestamp

Notes:
- If you need strict relational referential integrity to projects/users, you can add foreign keys if the project/reviewer tables are managed in the same DB, otherwise treat them as references and validate via Feign calls to research-service or auth-service.

---

## Persistence & migrations

- The pom includes MySQL connector; use MySQL (or compatible) as the production DB.
- Add a schema migration tool: Flyway or Liquibase. Example minimal Flyway migration:
  - V1__create_reviews_table.sql (create id BIGINT AUTO_INCREMENT PRIMARY KEY)
- For testing, prefer Testcontainers to start ephemeral MySQL containers during integration tests.

---

## Messaging & events

- The service has AMQP included (spring-boot-starter-amqp). Publish domain events when reviews are created/updated/deleted (e.g., review.created) so notification-service and others can consume.
- Use message structure:
  - eventType: "review.created"
  - payload: { reviewId, projectId, reviewerId, status, timestamp }

---

## File storage

- MinIO client is included for storing attachments (images, PDFs). If using MinIO:
  - ensure a bucket exists (MINIO_BUCKET)
  - secure MinIO credentials in your config server / secrets store

---

## How this service integrates with the other repos (brief reference)

- final-year-eureka-discovery-server: review-service registers here so gateway and other services discover it.
- final-year-project-config-server: centralizes configuration — review-service reads properties (DB, AMQP, MinIO, feature flags).
- final-year-project-api-gateway: external clients hit the gateway; the gateway routes review endpoints and performs (optional) authentication/authorization checkers.
- final-year-project-auth-microservice: provides authentication (JWT/OAuth2). review-service validates tokens or relies on gateway to authenticate and pass user/principal info.
- final-year-project-research-service: review-service may call it to verify project metadata and fetch project names via Feign.
- final-year-project-notification-microservice: subscribes to review events (AMQP) to send emails/notifications on new reviews.

(These are references only — the exact contracts (routes, message topics) should be kept consistent across repos.)

---

## Security considerations

- Do not store secrets in source. Use Config Server with encrypted values or environment variables / secret manager.
- Protect actuator endpoints in production.
- Verify and sanitize any file uploads stored in MinIO (virus scans, size limits).
- Use role-based access controls (RBAC) for endpoints that modify or delete reviews (e.g., only reviewers or admins).

---

## Improvements & checklist (recommended next changes)
- Add Flyway/Liquibase migrations to repo.
- Add full example application.yml and application-test.yml.
- Add a minimal README inside `REVIEW-SERVICE/src/main/resources` with runtime config keys and expected formats for event messages.
- Add Dockerfile and docker-compose files (repo-level) that start the full stack for local development.
- Add integration tests using Testcontainers, including tests that verify event publication to RabbitMQ.
- Add example Postman collection or OpenAPI / Swagger configuration for the API.
- Add sample Feign client interfaces and unit tests that mock network calls.

---

## Contact
Maintainer: @Gideon0123
