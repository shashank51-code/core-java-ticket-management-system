# Helpdesk Ticket Management System (Core Java)

A console-based helpdesk learning project that models employees, managers, users and support tickets using Core Java, object-oriented programming and JDBC/DAO-based database access.

## Features

- User login and signup
- Employee and support-team management
- Ticket creation, assignment, priority, status updates and history
- Separate DAO classes for database operations

## Project structure

| File | Purpose |
| --- | --- |
| `Application.java` | Console entry point and menu |
| `Employee.java`, `Manager.java`, `User.java`, `Ticket.java` | Application models and roles |
| `EmployeeDAO.java`, `TicketDAO.java`, `UserDAO.java` | Database access and ticket operations |
| `DBConnection.java` | JDBC connection setup |

## Run locally

Requires a Java JDK, PostgreSQL, the PostgreSQL JDBC driver and a local database with compatible `users`, `employees`, `tickets` and `ticket_history` tables. Configure the connection for your own test database. The database schema is not currently included in this repository, so complete database-backed execution requires that setup.

Compile the Java source and run `Application` with the JDBC driver available on the runtime classpath. Start with synthetic test data only.

This is the Core Java version of the project, not a Spring Boot web service. It is intended for local learning; production authentication and configuration require further work.
