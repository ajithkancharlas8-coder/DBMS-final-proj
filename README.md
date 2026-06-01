# Service Request Management System

A full-stack service request management app built with Spring Boot, Spring Security JWT, Spring Data JPA, MySQL, and vanilla HTML/CSS/JavaScript.

## Features

- Register and log in with JWT authentication.
- Role-based access for `USER`, `ADMIN`, and `SERVICE_PROVIDER`.
- Users can create, view, search, and update their own service requests.
- Admins and service providers can view all requests, assign requests, update statuses, add resolution notes, and delete requests.
- Status history is tracked in the `request_status` table.
- Search uses SQL `LIKE` matching for request title and description.

## Run Locally

1. Install Java 17, Maven, and MySQL.
2. Create the database:

```sql
SOURCE database/schema.sql;
SOURCE database/sample-data.sql;
```

3. Update MySQL credentials in `src/main/resources/application.properties`.
4. Start the backend:

```bash
mvn spring-boot:run
```

5. Open `http://localhost:8080`.

Sample accounts are created automatically on first startup when the `users` table is empty:

- `admin@example.com` / `password123`
- `provider@example.com` / `password123`
- `user@example.com` / `password123`

## REST APIs

- `POST /auth/register`
- `POST /auth/login`
- `POST /requests/create`
- `GET /requests/all`
- `PUT /requests/update/{id}`
- `DELETE /requests/delete/{id}`
- `GET /requests/search?category=Network&priority=HIGH&status=OPEN&keyword=wifi`

Use `Authorization: Bearer <token>` for request APIs.

## Optional MongoDB Extension

The project leaves room for an optional `request_logs` or `interaction_history` collection. A future version can add Spring Data MongoDB and write request events to MongoDB whenever a status changes.
