# Authentication & User Service (Spring Boot) - Cloneflix

This service manages all authentication, authorization, and user management functionality for the Cloneflix ecosystem. Built with Java and Spring Boot, it provides a robust and centralized security layer for the application.

---

## 🎯 Purpose

- **Secure User Management:** Handle the registration, retrieval, and updating of user profiles.
- **Authentication:** Process user logins and issue secure JSON Web Tokens (JWT) upon successful authentication.
- **Authorization:** Validate JWTs on incoming requests to protect endpoints and ensure users can only access their own data.

---

## 🛠️ Tech Stack

- **Language & Framework:** Java 21, Spring Boot 3.5
- **Security:** Spring Security 6+
- **Tokens:** JSON Web Tokens (JWT)
- **Database:** PostgreSQL
- **Build:** Maven

---

## ✨ Core Features

- **User Registration with Password Hashing:** Ensures user passwords are stored securely using industry-standard hashing algorithms (e.g., bcrypt).
- **JWT Issuance and Validation:** Generates short-lived access tokens on login and validates tokens on all protected API requests.
- **Protected API Endpoints:** Utilizes Spring Security to protect endpoints, ensuring only authenticated users can access sensitive data (e.g., their own profile).
- **Profile Management:** CRUD endpoints for users to manage their profile information.

---

## 🔌 API Endpoint Summary

| Method | Endpoint                | Description                                | Protected |
| :---   | :---------------------- | :----------------------------------------- |:---:|
| `POST` | `/auth/register`        | Create a new user account.                 | No  |
| `POST` | `/auth/login`           | Log in and receive a JWT access token.     | No  |
| `GET`  | `/users/me`             | Get the currently authenticated user's details. | Yes |
| `PUT`  | `/users/me`             | Update the currently authenticated user's details. | Yes |
| `GET`  | `/admin/users`          | **(Admin)** Get a list of all users.           | Yes |
| `PUT`  | `/admin/users/{userId}` | **(Admin)** Update a user's profile.           | Yes |