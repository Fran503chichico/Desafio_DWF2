# Desafio_DWF2
Desafio 2

This project is a professional RESTful API developed with Spring Boot to manage users and their subscriptions. It is based on a basic CRUD implementation from a previous challenge (Practical Challenge #1) and addresses real-world issues encountered during the initial implementation, such as incomplete or invalid data entries, inconsistent error messages, and lack of formal documentation.The API serves as a backend platform for external clients, providing robust data persistence, strict input validation, centralized error handling, and comprehensive API documentation. It follows industry best practices to ensure reliability, maintainability, and ease of integration.

Main functionalityUser management:Create, read, update, and delete users.Validate user data (e.g., email format, mandatory fields like name and date of birth).Subscription management:Create, read, update, and delete subscriptions linked to users.Control the relationships between users and subscriptions (one to many).CRUD operations:Full support for GET (retrieve), POST (create), PUT (update), and DELETE (remove) through REST endpoints.

Technologies and stackBackend framework: Spring Boot 3.xPersistence: Hibernate (JPA), Spring Data JPA (JpaRepository extension)Validation: Hibernate Validator (Jakarta Bean Validation 3.0)Error handling: Spring and @ControllerAdvice @ExceptionHandlerAPI documentation: SpringDoc OpenAPI (Swagger UI)Database: H2 (in-memory for development/testing); configurable for PostgreSQL/MySQL in productionBuild tool: MavenTesting: JUnit 5, Spring Boot test (basic unit/integration tests included)Others: Lombok (for reducing repetitive text), Jackson (JSON serialization)


PrerequisitesJava 17 or higherMaven 3.6+IDE (e.g., IntelliJ IDEA, Eclipse) with Spring Boot supportOptional: Docker for database setup

Due to problems with the weight of the file, a link to Drive is attached here to download the file
https://drive.google.com/file/d/1YtqXHSdJ2tcJ31HN5wMYUujplZdoMHBI/view?usp=sharing
