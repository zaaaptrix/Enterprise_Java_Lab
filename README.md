# Student Management System

A RESTful web service built with **Spring Boot** and **Java 21** for managing students and their enrolled courses. The application persists data in **MySQL** via **Spring Data JPA**, validates request payloads with **Jakarta Bean Validation**, handles errors centrally using `@RestControllerAdvice`, and secures endpoints with **Spring Security** (HTTP Basic authentication).

---

## Table of Contents

- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Implementation Steps](#implementation-steps)
- [Prerequisites](#prerequisites)
- [Instructions for Running the Application](#instructions-for-running-the-application)
- [API Endpoints](#api-endpoints)
- [Testing](#testing)
- [Key Concepts and Learning Outcomes](#key-concepts-and-learning-outcomes)

---

## Technology Stack

- **Language:** Java 21
- **Framework:** Spring Boot 4.1.1 (`spring-boot-starter-parent`)
- **Web Layer:** Spring Web MVC (`spring-boot-starter-webmvc`)
- **Persistence:** Spring Data JPA / Hibernate (`spring-boot-starter-data-jpa`)
- **Database:** MySQL (`mysql-connector-j`)
- **Security:** Spring Security (`spring-boot-starter-security`)
- **Validation:** Jakarta Bean Validation (`spring-boot-starter-validation`)
- **Developer Tools:** Spring Boot DevTools (`spring-boot-devtools`)
- **Testing:** Spring Boot WebMVC Test & `MockMvc` (`spring-boot-starter-webmvc-test`)
- **Build Tool:** Apache Maven (with included Maven Wrapper `mvnw` / `mvnw.cmd`)

---

## Project Structure

```text
student_management/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/com/example/ucs067/student_management/
    │   │   ├── StudentManagementApplication.java   # Application entry point (@SpringBootApplication)
    │   │   ├── Student.java                        # Student JPA entity & validation rules
    │   │   ├── Course.java                         # Course JPA entity
    │   │   ├── config/
    │   │   │   └── SecurityConfig.java             # Spring Security HTTP Basic & route rules
    │   │   ├── controller/
    │   │   │   └── HelloController.java            # REST API endpoints for students & courses
    │   │   ├── exception/
    │   │   │   └── GlobalExceptionHandler.java     # Centralized validation error handling
    │   │   └── repository/
    │   │       ├── StudentRepository.java          # JPA repository & derived queries for Student
    │   │       └── CourseRepository.java           # JPA repository for Course
    │   └── resources/
    │       └── application.properties              # Server, MySQL, JPA, and security config
    └── test/
        └── java/com/example/ucs067/student_management/
            └── StudentManagementApplicationTests.java # MockMvc integration tests
```

---

## Implementation Steps

1. **Project Setup & Dependencies (`pom.xml`)**
   - Initialized a Maven-based Spring Boot `4.1.1` project targeting Java `21`.
   - Added starters for Web MVC, Spring Data JPA, MySQL Connector/J, Bean Validation, Spring Security, DevTools, and WebMVC Test.

2. **Database & Application Configuration (`application.properties`)**
   - Configured the embedded server to listen on port `8081`.
   - Configured the MySQL datasource connection (`jdbc:mysql://localhost:3306/studentdb`), enabled Hibernate automatic schema updates (`spring.jpa.hibernate.ddl-auto=update`), and turned on SQL logging (`spring.jpa.show-sql=true`).
   - Configured default HTTP Basic authentication credentials (`spring.security.user.name` and `spring.security.user.password`).

3. **Domain Modeling & Entity Relationships (`Student.java`, `Course.java`)**
   - Created the `Student` entity mapped to the `students` table with auto-generated primary keys (`GenerationType.IDENTITY`), `@NotBlank` validation on `name`, and `@NotBlank` + `@Email` validation on `email`.
   - Created the `Course` entity with `id`, `courseName`, and `credits`.
   - Defined a bidirectional **One-to-Many / Many-to-One** relationship (`@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)` on `Student` and `@ManyToOne` on `Course`), using `@JsonManagedReference` and `@JsonBackReference` to prevent infinite recursion during JSON serialization.

4. **Data Access Layer (`StudentRepository.java`, `CourseRepository.java`)**
   - Extended `JpaRepository<Student, Integer>` and `JpaRepository<Course, Integer>` to inherit standard CRUD, pagination, and sorting operations.
   - Added derived query methods in `StudentRepository`: `findByName(String name)`, `findByNameContaining(String keyword)`, and `findByEmail(String email)`.

5. **REST Controller (`HelloController.java`)**
   - Injected `StudentRepository` and `CourseRepository` via constructor injection.
   - Exposed endpoints for basic health/sample responses, full CRUD operations on students, paginated and sorted student listings, search endpoints by name/keyword/email, and course assignment (`POST /students/{studentId}/courses`) and retrieval (`GET /courses`).

6. **Request Validation & Centralized Error Handling (`GlobalExceptionHandler.java`)**
   - Enabled request body validation with `@Valid` on `POST /students` and `PUT /students/{id}`.
   - Implemented `@RestControllerAdvice` to catch `MethodArgumentNotValidException` and return structured `400 Bad Request` JSON responses mapping each invalid field to its validation message.

7. **API Security (`SecurityConfig.java`)**
   - Configured a `SecurityFilterChain` bean that disables CSRF for REST API usage, allows public unauthenticated access to `GET /hello`, requires authentication for all other endpoints, and enables HTTP Basic authentication.

8. **Integration Testing (`StudentManagementApplicationTests.java`)**
   - Added `@SpringBootTest` and `@AutoConfigureMockMvc` tests to verify Spring context loading, the public `/hello` endpoint, and validation failure handling on invalid student input.

---

## Prerequisites

Make sure the following tools are installed on your machine:

- **Java Development Kit (JDK) 21**
- **MySQL Server** (running on `localhost:3306`)
- **Git** (optional, for cloning)
- **Maven** (optional—this repository includes the Maven Wrapper `mvnw` / `mvnw.cmd`)

---

## Instructions for Running the Application

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd student_management
```

### 2. Create the MySQL Database

Log in to your MySQL server and create the `studentdb` database:

```sql
CREATE DATABASE studentdb;
```

### 3. Configure Database & Security Properties

Inspect [`src/main/resources/application.properties`](src/main/resources/application.properties) and update the MySQL credentials to match your local MySQL installation if needed:

```properties
spring.application.name=student_management
server.port=8081
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=MySQL#18
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=admin
spring.security.user.password=admin123
```

> **Note:** When pushing to a public GitHub repository, avoid committing real production or personal database passwords.

### 4. Build and Run the Application

**On Windows (PowerShell or Command Prompt):**

```powershell
.\mvnw.cmd spring-boot:run
```

**On macOS / Linux:**

```bash
./mvnw spring-boot:run
```

Once started, the application will be available at:

```text
http://localhost:8081
```

Hibernate will automatically create/update the `students` and `course` tables in `studentdb` on startup.

---

## API Endpoints

All endpoints except `GET /hello` require **HTTP Basic Authentication** (default credentials in `application.properties`: username `admin`, password `admin123`).

### General / Sample Endpoints

| Method | Endpoint   | Auth Required | Description |
| ------ | ---------- | ------------- | ----------- |
| `GET`  | `/hello`   | No            | Returns `"Hello, Spring Boot!"` |
| `GET`  | `/student` | Yes           | Returns a sample `Student` JSON object (`Rahul`) |

### Student Endpoints

| Method   | Endpoint                                     | Auth Required | Description |
| -------- | -------------------------------------------- | ------------- | ----------- |
| `GET`    | `/students`                                  | Yes           | Retrieve all students |
| `GET`    | `/students/{id}`                             | Yes           | Retrieve a student by ID (`404` if not found) |
| `GET`    | `/students/page?page=0&size=5&sort=name,asc` | Yes           | Retrieve students with pagination and sorting |
| `GET`    | `/students/sort/name`                        | Yes           | Retrieve all students sorted alphabetically by `name` |
| `GET`    | `/students/search/name/{name}`               | Yes           | Find students matching exact `name` |
| `GET`    | `/students/search/name/contains/{keyword}`   | Yes           | Find students whose `name` contains `keyword` |
| `GET`    | `/students/search/email/{email}`             | Yes           | Find students matching `email` |
| `POST`   | `/students`                                  | Yes           | Create a new student (validated with `@Valid`) |
| `PUT`    | `/students/{id}`                             | Yes           | Update an existing student's `name` and `email` |
| `DELETE` | `/students/{id}`                             | Yes           | Delete a student (and cascade-delete their courses) |

### Course Endpoints

| Method | Endpoint                         | Auth Required | Description |
| ------ | -------------------------------- | ------------- | ----------- |
| `GET`  | `/courses`                       | Yes           | Retrieve all courses |
| `POST` | `/students/{studentId}/courses`  | Yes           | Add a course to an existing student |

### Example `curl` Requests

**Public endpoint:**
```bash
curl http://localhost:8081/hello
```

**Create a student:**
```bash
curl -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Aarav Sharma\",\"email\":\"aarav@example.com\"}"
```

**Get all students:**
```bash
curl -u admin:admin123 http://localhost:8081/students
```

**Assign a course to student ID `1`:**
```bash
curl -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d "{\"courseName\":\"Database Systems\",\"credits\":4}"
```

**Paginated query:**
```bash
curl -u admin:admin123 "http://localhost:8081/students/page?page=0&size=5&sort=name,asc"
```

---

## Testing

The test suite in [`StudentManagementApplicationTests.java`](src/test/java/com/example/ucs067/student_management/StudentManagementApplicationTests.java) uses `@SpringBootTest` and `MockMvc` to test application context startup, the `/hello` endpoint, and validation responses.

Run the tests with:

**Windows:**
```powershell
.\mvnw.cmd test
```

**macOS / Linux:**
```bash
./mvnw test
```

*(Ensure your configured MySQL database is running before executing `@SpringBootTest` tests.)*

---

## Key Concepts and Learning Outcomes

Through designing and implementing this project, the following core backend engineering concepts and learning outcomes were achieved:

1. **Spring Boot Architecture & Dependency Injection**
   - Understanding auto-configuration (`@SpringBootApplication`), externalized configuration via `application.properties`, and constructor-based dependency injection between controllers and repositories.
2. **RESTful API Design with Spring MVC**
   - Building clean HTTP endpoints using `@RestController`, HTTP method mappings (`@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`), `@PathVariable`, `@RequestBody`, and appropriate HTTP status codes via `ResponseEntity` (`200 OK`, `400 Bad Request`, `404 Not Found`).
3. **ORM & Relational Mapping with Spring Data JPA / Hibernate**
   - Mapping Java classes to MySQL tables with `@Entity` and `@Table`.
   - Modeling `@OneToMany` and `@ManyToOne` associations with `CascadeType.ALL` and `orphanRemoval = true`, and resolving bidirectional JSON infinite-loop serialization using `@JsonManagedReference` and `@JsonBackReference`.
4. **Repository Pattern, Derived Queries, Pagination & Sorting**
   - Leveraging `JpaRepository` to eliminate boilerplate SQL, defining custom finder methods via Spring Data naming conventions (`findByName`, `findByNameContaining`, `findByEmail`), and implementing scalable data retrieval with `Pageable` and `Sort`.
5. **Input Validation & Centralized Exception Handling**
   - Enforcing data integrity at the API boundary using Jakarta Validation annotations (`@NotBlank`, `@Email`, `@Valid`) and decoupling error formatting from controller logic using `@RestControllerAdvice` and `@ExceptionHandler`.
6. **Securing REST APIs with Spring Security**
   - Configuring a custom `SecurityFilterChain` to distinguish public routes from protected resources, enabling HTTP Basic authentication, and understanding CSRF configuration for stateless/API endpoints.
7. **Automated Integration Testing**
   - Writing controller and context tests with `@SpringBootTest`, `@AutoConfigureMockMvc`, and `MockMvc` to verify endpoint status codes and JSON payloads.
