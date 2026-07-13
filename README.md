# Task Manager REST API

A hands-on Spring Boot CRUD API built to learn core Spring Boot concepts from scratch — entities, repositories, services, controllers, DTOs, validation, and global exception handling, all wired together end to end.

## Stack

- Java 17
- Spring Boot 3.2.5
- Spring Data JPA (Hibernate)
- H2 in-memory database
- Bean Validation (`spring-boot-starter-validation`)
- springdoc-openapi (Swagger UI)
- Lombok
- Maven

## Project Structure

```
src/main/java/com/learn/taskmanager/
├── TaskManagerApplication.java   ← entry point
├── controller/
│   └── TaskController.java       ← REST endpoints
├── service/
│   └── TaskService.java          ← business logic
├── repository/
│   └── TaskRepository.java       ← Spring Data JPA repository
├── entity/
│   ├── Task.java                 ← DB table mapping
│   └── TaskStatus.java           ← TODO / IN_PROGRESS / DONE
├── dto/
│   ├── TaskRequest.java          ← request shape (validated)
│   ├── TaskResponse.java         ← response shape
│   └── ErrorResponse.java        ← error response shape
└── exception/
    ├── ResourceNotFoundException.java
    └── GlobalExceptionHandler.java

src/main/resources/
└── application.properties        ← server, DB, JPA, Swagger config
```

Layering rules followed throughout: controllers only handle HTTP and delegate to services; services hold business logic and talk to repositories; repositories only talk to the DB; entities never leave the service layer (DTOs handle that boundary).

## What's Implemented

- **Entity** — `Task` mapped to a `tasks` table (`id`, `title`, `description`, `status`, `createdAt`, `updatedAt`) using Lombok (`@Getter`/`@Setter`/`@NoArgsConstructor`) plus Hibernate's `@CreationTimestamp`/`@UpdateTimestamp`.
- **Repository** — `TaskRepository extends JpaRepository<Task, Long>` with a derived query method `findByStatus(TaskStatus status)`.
- **Service** — `TaskService` (constructor injection via Lombok's `@RequiredArgsConstructor`, `@Transactional`) implements full CRUD plus status filtering, throwing `ResourceNotFoundException` when a task isn't found.
- **Controller** — `TaskController` exposes REST endpoints under `/api/tasks`, annotated for Swagger/OpenAPI docs.
- **DTOs** — `TaskRequest` (validated with `@NotBlank`, etc.) and `TaskResponse` decouple the API shape from the entity.
- **Validation** — `@Valid` on request bodies, enforced via `spring-boot-starter-validation`.
- **Global exception handling** — `@RestControllerAdvice`-based `GlobalExceptionHandler` returns structured `ErrorResponse` JSON for both `ResourceNotFoundException` and validation failures, instead of Spring's default HTML error page or raw stack traces.
- **H2 in-memory DB** — schema is created on startup and dropped on shutdown (`ddl-auto=create-drop`); SQL is logged to the console for learning.
- **Swagger UI** — interactive API docs and try-it-out support.

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/{id}` | Get task by ID |
| GET | `/api/tasks/status/{status}` | Filter tasks by status |
| POST | `/api/tasks` | Create a new task |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task |

**Task Status values:** `TODO`, `IN_PROGRESS`, `DONE`

## How to Run

```bash
# From project root
mvn spring-boot:run

# Or build and run the jar
mvn clean package
java -jar target/task-manager-0.0.1-SNAPSHOT.jar
```

Then open:
- API: `http://localhost:8080/api/tasks`
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- Raw OpenAPI JSON: `http://localhost:8080/v3/api-docs`
- H2 Console: `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:taskdb`, user `sa`, no password)

## How to Test the API (curl examples)

```bash
# Create a task
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn Spring Boot","description":"Work through the task manager project"}'

# Get all tasks
curl http://localhost:8080/api/tasks

# Get one task
curl http://localhost:8080/api/tasks/1

# Filter by status
curl http://localhost:8080/api/tasks/status/TODO

# Update a task
curl -X PUT http://localhost:8080/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn Spring Boot","description":"Done!","status":"DONE"}'

# Delete a task
curl -X DELETE http://localhost:8080/api/tasks/1
```

## What's Next

1. **Spring Security** — add login/JWT auth to this API
2. **PostgreSQL** — swap H2 for a real database, learn migrations with Flyway
3. **Testing** — `@SpringBootTest`, `@WebMvcTest`, `MockMvc`, Testcontainers
4. **Spring Boot Actuator** — health checks, metrics
5. **Pagination** — `Pageable` in JPA queries
6. **Profiles** — `application-dev.properties` vs `application-prod.properties`

See [CLAUDE.md](CLAUDE.md) for the full concept-by-concept learning notes behind this project.
