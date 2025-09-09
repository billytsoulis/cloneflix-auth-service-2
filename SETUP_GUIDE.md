# Spring Boot & PostgreSQL Setup Guide (Windows 11 + VS Code)

This guide provides a step-by-step process to set up the Spring Boot development environment for the Authentication & User Service, including the PostgreSQL database, on a Windows 11 machine using Visual Studio Code.

---

## 📋 Prerequisites

Before you begin, ensure you have the following software installed:

1.  **Java JDK 21:**
    - Download from [Oracle](https://www.oracle.com/java/technologies/downloads/#jdk21-windows) or use a manager like [SDKMAN!](https://sdkman.io/install).
    - Verify your installation by opening a terminal and running `java --version`.

2.  **Apache Maven:**
    - Download from the [Maven website](https://maven.apache.org/download.cgi).
    - Follow the installation instructions and ensure the `bin` directory is in your system's `PATH` environment variable.
    - Verify by running `mvn -v` in a terminal.

3.  **PostgreSQL:**
    - Download the installer from the [official website](https://www.postgresql.org/download/windows/).
    - During installation, remember the password you set for the default `postgres` superuser.

4.  **Visual Studio Code:**
    - Download from the [official website](https://code.visualstudio.com/).

5.  **VS Code Extensions:**
    - Open VS Code, go to the Extensions view (Ctrl+Shift+X), and install the following:
      - **"Extension Pack for Java"** (by Microsoft)
      - **"Spring Boot Extension Pack"** (by VMware)

---

## Step 1: Create the PostgreSQL Database

First, we need to create a dedicated database for our service.

1.  **Open the SQL Shell (psql):** Find "SQL Shell (psql)" in your Start Menu.
2.  **Connect to the Server:** Press Enter to accept the defaults for Server, Database, Port, and Username. Enter the password you created during installation when prompted.
3.  **Create the Database:** Run the following SQL command to create the database. The semicolon at the end is important.
    ```sql
    CREATE DATABASE cloneflix_auth;
    ```
4.  **Verify (Optional):** You can list all databases to confirm it was created by running:
    ```sql
    \l
    ```
5.  **Exit:** Type `\q` and press Enter to exit the shell.

---

## Step 2: Initialize the Spring Boot Project

We will use the Spring Initializr built into VS Code to create the project.

1.  **Open the Command Palette:** In VS Code, press `Ctrl+Shift+P`.
2.  **Start the Initializr:** Type "Spring Initializr" and select **"Spring Initializr: Create a Maven Project..."**.
3.  **Follow the Prompts:**
    - **Spring Boot Version:** Select the latest stable version (e.g., 3.3.x).
    - **Language:** Choose **Java**.
    - **Group Id:** `com.cloneflix`
    - **Artifact Id:** `auth-service`
    - **Packaging Type:** Choose **Jar**.
    - **Java Version:** Select **21**.
    - **Dependencies:** This is the most important step. Search for and select the following dependencies one by one:
      - `Spring Web`
      - `Spring Security`
      - `Spring Data JPA`
      - `PostgreSQL Driver`
4.  **Generate the Project:** Select a folder on your computer to save the new project. VS Code will generate the files and ask if you want to open it. Click **"Open"**.

---

## Step 3: Configure the Application

Now, we'll connect our Spring Boot application to the database we created.

1.  **Open `application.properties`:** In the VS Code explorer, navigate to `src/main/resources/` and open the `application.properties` file.
2.  **Add Configuration:** Paste the following configuration into the file. **Remember to replace `your_postgres_password` with the actual password you set during the PostgreSQL installation.**

    ```properties
    # Server Port Configuration
    server.port=8080

    # PostgreSQL Database Connection
    spring.datasource.url=jdbc:postgresql://localhost:5432/cloneflix_auth
    spring.datasource.username=postgres
    spring.datasource.password=your_postgres_password

    # JPA and Hibernate Configuration
    # 'update' automatically updates the schema based on your entities.
    # Use 'validate' in production.
    spring.jpa.hibernate.ddl-auto=update
    spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
    spring.jpa.show-sql=true
    ```

---

## Step 4: Run the Application

With the configuration in place, you are ready to start the server.

1.  **Wait for Dependencies:** Allow a moment for Maven to download all the project dependencies. You can see the progress in the VS Code status bar.
2.  **Open the Main Class:** Navigate to `src/main/java/com/cloneflix/authservice/` and open the `AuthServiceApplication.java` file.
3.  **Run the Application:** You should see **"Run"** and **"Debug"** links just above the `public static void main` method. Click **"Run"**.
    - *Alternative Method:* Open the terminal directly in VS Code (`Ctrl+` `) and run the command:
      ```bash
      mvn spring-boot:run
      ```

4.  **Check the Output:** The **TERMINAL** or **DEBUG CONSOLE** panel will open and display the startup logs. A successful start will end with a line similar to:
    ```
    ... : Started AuthServiceApplication in X.XXX seconds (JVM running for Y.YYY)
    ```

You now have a fully functional Spring Boot application running and connected to your PostgreSQL database!

5. **Run pgAdmin 4 (open powershell)** 
## 
- pg_ctl -D "C:\postgres-data\cloneflix" start
- go to the auth-service path and run 
./mvnw clean install
./mvnw spring-boot:run
