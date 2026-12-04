# -Role-Based-Access-Control-RBAC-using-Spring-Security
A Role-Based Access Control (RBAC) system developed using Java, Spring Boot, and Spring Security. Implements user authentication and authorization to restrict API endpoint access based on assigned roles. Integrates a database to manage user credentials and roles, ensuring controlled access to application resources.
# Role-Based Access Control (RBAC) with Spring Security

## Project Overview

This project is a REST API application built with Java and Spring Boot. It uses Spring Security to authenticate users and authorize access to employee API endpoints based on their assigned roles.

User credentials and role information are stored in a MySQL database. The application uses HTTP Basic Authentication for API requests.

## Technologies Used

- Java
- Spring Boot
- Spring Security
- MySQL
- JDBC
- Postman

## Features

- Database-backed user authentication.
- Role-based authorization for REST API endpoints.
- Different permissions for viewing, creating, updating, and deleting employee records.
- Access restrictions enforced through Spring Security.
- API testing using Postman.

## User Roles and Permissions

The application implements three roles:

| Role | Permissions |
|---|---|
| `ROLE_EMPLOYEE` | Can access employee GET endpoints to view employee records. |
| `ROLE_MANAGER` | Can access employee GET, POST, PUT, and PATCH endpoints. |
| `ROLE_ADMIN` | Can access employee GET endpoints and the DELETE endpoint. |

**Important:** The endpoint rules use Spring Security's `hasRole()` method. Spring Security automatically looks for authorities with the `ROLE_` prefix. For example, `hasRole("EMPLOYEE")` checks for `ROLE_EMPLOYEE`.

## API Endpoints and Access

The following access rules are configured in the security configuration:

| HTTP Method | Endpoint | Required Role | Purpose |
|---|---|---|---|
| `GET` | `/api/employees` | `ROLE_EMPLOYEE` | Retrieve the employee list. |
| `GET` | `/api/employees/**` | `ROLE_EMPLOYEE` | Retrieve employee resource(s) under this path, including an individual employee endpoint. |
| `POST` | `/api/employees/**` | `ROLE_MANAGER` | Create an employee resource. |
| `PUT` | `/api/employees/**` | `ROLE_MANAGER` | Update an employee resource. |
| `PATCH` | `/api/employees/**` | `ROLE_MANAGER` | Partially update an employee resource. |
| `DELETE` | `/api/employees/**` | `ROLE_ADMIN` | Delete an employee resource. |

Requests without valid authentication or the required role are denied by Spring Security.

## Database

The project uses MySQL. The database shown in the project is named `employee_directory` and contains these tables:

- `users` — stores user account information.
- `authorities` — stores the roles/authorities assigned to users.
- `employee` — stores employee records.

The authentication configuration uses `JdbcUserDetailsManager` with the configured data source to load user details from the database.

## Setup and Run

1. Clone this repository:

   ```bash
   git clone <repository-url>
   cd <project-folder>
   ```

2. Create the MySQL database:

   ```sql
   CREATE DATABASE employee_directory;
   ```

3. Configure the database connection in `src/main/resources/application.properties`. Use your own MySQL username and password:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/employee_directory
   spring.datasource.username=YOUR_MYSQL_USERNAME
   spring.datasource.password=YOUR_MYSQL_PASSWORD
   ```

4. Ensure the required `users`, `authorities`, and `employee` tables are created and populated with users and role assignments.

5. Run the Spring Boot application from your IDE or using the Maven wrapper:

   ```bash
   ./mvnw spring-boot:run
   ```

   On Windows:

   ```bat
   mvnw.cmd spring-boot:run
   ```

6. The API is configured to run on port `8080` in the demonstrated setup.

## Testing with Postman

1. Start the Spring Boot application.
2. Open Postman and create a request to an endpoint, for example:

   ```http
   GET http://localhost:8080/api/employees
   ```

3. Open the **Authorization** tab.
4. Select **Basic Auth** and enter a database user account.
5. Send the request and check the response.
6. Repeat with users assigned different roles to verify that endpoint access changes according to their authorities.

A request without authentication or with insufficient permissions should be rejected.

## Notes

- The role-to-endpoint mapping above reflects the authorization rules configured in the project's Spring Security configuration.
- Actual access also depends on the roles assigned to each user in the `authorities` table.
- Do not commit real database passwords or production credentials to GitHub. Use environment variables or a local, untracked configuration file for secrets.

## License

Add a license to this repository if you intend to distribute or reuse the project.
