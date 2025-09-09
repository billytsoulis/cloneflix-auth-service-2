# Spring Boot Backend: Implementation Plan

This document outlines the step-by-step plan for developing the Java-based Authentication and User Service for Cloneflix using Spring Boot.

---

### Step 1: Project Setup & Dependencies

**Description:**
Initialize a new Spring Boot project and add all the necessary dependencies for web, security, database access, and JWT handling.
- **Tasks:**
  - Use Spring Initializr to generate the project skeleton.
  - Add dependencies to `pom.xml`:
    - `spring-boot-starter-web`
    - `spring-boot-starter-security`
    - `spring-boot-starter-data-jpa`
    - `postgresql` (PostgreSQL Driver)
    - `jjwt-api`, `jjwt-impl`, `jjwt-jackson` (for JWTs)
  - Configure the database connection in `application.properties`.

---

### Step 2: Database Entity & Repository

**Description:**
Define the data model for a `User` and create the repository interface to interact with the database.
- **Tasks:**
  - Create a `User` entity class with JPA annotations (`@Entity`, `@Table`, `@Id`, etc.). Include fields for id, username, email, and password.
  - Create a `UserRepository` interface that extends `JpaRepository<User, Long>`.
  - Add custom query methods like `findByEmail` to the repository.

---

### Step 3: Implement User Service

**Description:**
Create a service layer to encapsulate the business logic for user management, including password hashing.
- **Tasks:**
  - Create a `UserService` class.
  - Implement a `registerUser` method that takes user details, hashes the password using `BCryptPasswordEncoder`, and saves the new user via the repository.
  - Implement methods to find users by email or ID.

---

### Step 4: Configure Spring Security

**Description:**
Set up the core security configuration to define which endpoints are public and which are protected.
- **Tasks:**
  - Create a `SecurityConfig` class annotated with `@Configuration` and `@EnableWebSecurity`.
  - Define a `SecurityFilterChain` bean.
  - In the filter chain, configure HTTP security to permit access to `/auth/**` and require authentication for all other endpoints.
  - Define a `BCryptPasswordEncoder` bean to be used for password hashing.

---

### Step 5: Implement JWT Generation & Validation

**Description:**
Create a dedicated service to handle all JWT-related operations and a filter to process tokens on incoming requests.
- **Tasks:**
  - Create a `JwtService` to generate a JWT after a successful login and to validate/parse a token from a request.
  - Implement a `JwtAuthenticationFilter` that extends `OncePerRequestFilter`.
  - In the filter, extract the JWT from the `Authorization` header, validate it using `JwtService`, and if valid, set the `Authentication` in the `SecurityContextHolder`.
  - Add this custom filter to the Spring Security filter chain before the default username/password filter.

---

### Step 6: Build Authentication Endpoints

**Description:**
Create the public-facing REST controller for user registration and login.
- **Tasks:**
  - Create an `AuthController` with `POST /auth/register` and `POST /auth/login` endpoints.
  - The `register` endpoint will use the `UserService` to create a new user.
  - The `login` endpoint will use Spring Security's `AuthenticationManager` to authenticate credentials. Upon success, it will use `JwtService` to generate and return a JWT.

---

### Step 7: Build Protected User & Admin Endpoints

**Description:**
Implement the endpoints that require a valid JWT for access.
- **Tasks:**
  - Create a `UserController` for authenticated users to manage their own profiles (e.g., `GET /users/me`, `PUT /users/me`).
  - Create an `AdminController` for administrative actions (e.g., `GET /admin/users`).
  - Secure the admin endpoints using method-level security (`@PreAuthorize("hasRole('ADMIN')")`) after enabling it.

---

### Step 8: Containerization & Documentation

**Description:**
Prepare the application for deployment using Docker.
- **Tasks:**
  - Create a `Dockerfile` that uses a multi-stage build to compile the Java application with Maven and then copies the resulting `.jar` file into a slim JRE image.
  - Create a `docker-compose.yml` file to easily run the service alongside a PostgreSQL database for local development.
  - Ensure API documentation is clear.
