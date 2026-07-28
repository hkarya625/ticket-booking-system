# 🎟️ Event Ticket Platform — Backend (Spring Boot)

A backend REST API for an event ticketing platform, built by following Devtiro's *"Build an Event Ticket Platform with Spring Boot"* series.

> ⚠️ **Note:** Only the **backend** has been implemented in this project. The React frontend shown in the original tutorial has not been built. This API can currently be tested using tools like **Postman** or **cURL**.

---

## 📖 About

This project implements the backend for a multi-role event ticketing platform, supporting three types of users:

- **Organizers** — create, manage, and publish events
- **Attendees** — browse published events, purchase tickets, and view their tickets (with QR codes)
- **Staff** — validate tickets at the event entrance via QR code scanning

---

## 🧰 Tech Stack

- **Java**
- **Spring Boot**
- **Spring Security** (role-based authorization)
- **Spring Data JPA**
- **PostgreSQL**
- **Keycloak** (authentication & identity/user provisioning)
- **MapStruct** (DTO ↔ entity mapping)

---

## ✨ Features

- ✅ Create, list, get, update, and delete events (organizer-only)
- ✅ List & search **published** events (public/attendee-facing)
- ✅ Get a single published event's details
- ✅ Purchase tickets for an event
- ✅ QR code generation for each purchased ticket
- ✅ List a user's tickets & view individual ticket details
- ✅ Retrieve a ticket's QR code
- ✅ Validate tickets (staff-only, via QR code)
- ✅ Role-based access control (Organizer / Attendee / Staff) via Keycloak roles
- ✅ User auto-provisioning on first authenticated request
- ✅ Global exception handling
- ✅ Spring Data JPA auditing (created/updated metadata)

---

## 🗂️ Domain Model

- **User** — organizer, attendee, or staff (role determined via Keycloak)
- **Event** — created by an organizer; has a draft/published state
- **TicketType** — defines ticket categories/pricing for an event
- **Ticket** — purchased by an attendee, linked to a `TicketType`
- **TicketValidation** — record of a ticket being validated/checked-in

---

## 📁 Project Structure

```
src/main/java/.../
 ├── config/            # Security, Keycloak & app-level configuration
 ├── controller/         # REST controllers (event, ticket endpoints)
 ├── dto/                # Request/response DTOs
 ├── entity/             # JPA entities (User, Event, Ticket, TicketType, etc.)
 ├── exception/           # Custom exceptions & global exception handler
 ├── mapper/              # MapStruct mappers
 ├── repository/          # Spring Data JPA repositories
 ├── security/            # Role extraction, user provisioning filter
 ├── service/             # Business logic
 └── Application.java     # Main Spring Boot application entry point

src/main/resources/
 └── application.properties  # DB, Keycloak & app configuration
```



---

## ⚙️ Prerequisites

- Java 17+
- Maven
- PostgreSQL running locally (or a remote instance)
- Keycloak running locally (or a remote instance), with a realm configured for this app

---

## 🚀 Backend Setup

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```

2. **Run PostgreSQL & Keycloak** (e.g. via Docker Compose, if you have one set up)

3. **Configure the database & Keycloak connection**

   Update `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/event_ticket_db
   spring.datasource.username=postgres
   spring.datasource.password=yourpassword

   spring.security.oauth2.resourceserver.jwt.issuer-uri=http://localhost:8080/realms/event-ticket-app
   ```

4. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

   📍 Backend runs on: `http://localhost:8080` 

---

## 📌 Sample API Endpoints

> Update these to match your actual controller mappings.

### Events (Organizer)

| Method | Endpoint             | Description                     |
|--------|-----------------------|----------------------------------|
| POST   | `/api/v1/events`      | Create a new event               |
| GET    | `/api/v1/events`      | List the organizer's events      |
| GET    | `/api/v1/events/{id}` | Get a single event                |
| PUT    | `/api/v1/events/{id}` | Update an event                   |
| DELETE | `/api/v1/events/{id}` | Delete an event                   |

### Published Events (Attendee)

| Method | Endpoint                          | Description                     |
|--------|-------------------------------------|-----------------------------------|
| GET    | `/api/v1/events/published`         | List published events             |
| GET    | `/api/v1/events/published/search`  | Search published events           |
| GET    | `/api/v1/events/published/{id}`    | Get a published event's details   |

### Tickets

| Method | Endpoint                                  | Description                        |
|--------|---------------------------------------------|---------------------------------------|
| POST   | `/api/v1/events/{eventId}/tickets`          | Purchase a ticket for an event         |
| GET    | `/api/v1/tickets`                           | List the current user's tickets        |
| GET    | `/api/v1/tickets/{id}`                      | Get ticket details                      |
| GET    | `/api/v1/tickets/{id}/qr-code`              | Get a ticket's QR code                  |
| POST   | `/api/v1/tickets/validate`                  | Validate a ticket (staff-only)          |

---

## 🔐 Roles & Access

Access is controlled via roles issued by Keycloak in the JWT:

- `ORGANIZER` — manage events
- `ATTENDEE` — browse events, purchase & view tickets
- `STAFF` — validate tickets at check-in

---



## 📚 Reference

Built by following: [Build an Event Ticket Platform with Spring Boot — Full Build](https://www.youtube.com/watch?v=vK-KQZ8cpbU) by **Devtiro**.

---
