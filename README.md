# E-Commerce Order Management API & PostgreSQL Analytics

Backend REST API and relational PostgreSQL database for an online shop domain, built with **Java 17**, **Spring Boot (JdbcTemplate)**, and **Docker Compose*.

## Features

- **Normalized Relational Schema (`schema.sql`):** 7 tables (`adresse`, `kunde`, `kunde_hat_adressen`, `mitarbeiter`, `bestellung`, `produkt`, `bestellposition`) with foreign keys (`ON DELETE CASCADE`), regex/domain `CHECK` constraints, and auto-generated IDs.
- **Transactional PL/pgSQL Triggers:**
  - Enforces valid order cancellation transitions (`status` can only move to `'storniert'` from `'neu'` or `'bezahlt'`).
  - Automatically validates and updates product stock (`lagerbestand`) on order item inserts, quantity updates, deletions, and order cancellations.
- **Analytical SQL Views:**
  - `v_kunde_summe_anzahl_bestellungen`: Order count and total revenue per customer.
  - `v_produkt_verkaufszahlen`: Units sold, revenue, and order count per product.
  - `v_mitarbeiter_uebersicht`: Managed orders and created products per employee.
  - `v_mitarbeiter_bestellstatus_uebersicht`: Order counts across all 5 statuses for every employee.
- ** REST API (`JdbcTemplate`):** SQL queries mapped via Spring `JdbcTemplate` (no JPA).
- **Database Setup:** Reproducible PostgreSQL 17.7 initialization via Docker Compose.

## Tech Stack

- **Database:** PostgreSQL 17.7, PL/pgSQL
- **Backend:** Java 17, Spring Boot 3.5.8 (`spring-boot-starter-web`, `spring-boot-starter-jdbc`)
- **API Docs:** `springdoc-openapi-starter-webmvc-ui` (Swagger UI)
- **Build & Infra:** Maven, Docker Compose

## Project Structure

```text
docker-compose.yml             
docker-compose-persistent.yml   # Persistent PostgreSQL setup
spring-boot/
  pom.xml
  src/main/
    java/com/dbw/spring_boot/
      Application.java
      controller/               # REST endpoints (CRUD, login, reporting views)
      model/                    # Domain & report DTOs
      repository/               # Raw JDBC / JdbcTemplate SQL repositories
    resources/
      application.properties
      schema.sql                # Tables, CHECK constraints, PL/pgSQL triggers & views
      data.sql                  # Sample seed data
```

## Getting Started

### Prerequisites
- Docker & Docker Compose
- Java 17
- Maven

### 1. Start PostgreSQL
From the repository root:
```bash
docker compose up -d
```
*(Or use `docker compose -f docker-compose-persistent.yml up -d` for persistent data in `./db-data`.)*

### 2. Run the Spring Boot Application
```bash
cd spring-boot
mvn clean install
mvn spring-boot:run
```

### 3. Use the API
- **Landing Page:** `http://localhost:8080/`
- **Swagger UI:** `http://localhost:8080/swagger-ui/index.html`

## API Endpoints Overview

| Resource | Methods | Endpoint | Description |
| :--- | :--- | :--- | :--- |
| Employees | `GET`, `POST`, `DELETE` | `/mitarbeiter` | List all, filter by `?id=`, create, or delete employees |
| Customers | `GET`, `POST`, `PUT` | `/kunden` | List all (incl. addresses), filter by `?id=` or `?email=`, create, update |
| Addresses | `GET`, `POST`, `PUT` | `/adressen` | List all, filter by `?id=`, create, update |
| Products | `GET`, `POST`, `PATCH`, `DELETE` | `/produkte` | List all, filter by `?sku=`, create, update stock (`lagerbestand`), delete |
| Orders | `GET`, `POST`, `DELETE` | `/bestellungen` | List all (incl. line items), filter by `?id=`, create, delete |
| Order Items | `GET`, `POST`, `DELETE` | `/bestellpositionen` | List all, filter by `?id=`, create (auto-calculates total price), delete |
| Auth | `POST` | `/login/mitarbeiter`, `/login/kunde` | Simplified credential check per coursework specification |
| Reports | `GET` | `/report/kunde/summe-anzahl-bestellungen` | Query `v_kunde_summe_anzahl_bestellungen` |
| Reports | `GET` | `/report/produkt/verkaufszahlen` | Query `v_produkt_verkaufszahlen` |
| Reports | `GET` | `/report/mitarbeiter/uebersicht` | Query `v_mitarbeiter_uebersicht` |
| Reports | `GET` | `/report/mitarbeiter/bestellstatus-uebersicht` | Query `v_mitarbeiter_bestellstatus_uebersicht` |

> **Note:** Authentication endpoints (`/login/*`) perform direct password comparison as specified in the academic assignment for simplicity and are not intended for production use without proper password hashing (e.g., BCrypt/Argon2).
