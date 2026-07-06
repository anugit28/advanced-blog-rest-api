# Advanced Content Management REST API 

A robust, production-ready backend REST API for a fully functional blogging and content management platform. This project demonstrates modern backend architecture, secure token-based authentication, and cloud-database integration.

##  Core Features

* **JWT Security:** Completely secured endpoints using JSON Web Tokens (JWT) and Spring Security.
* **Role-Based Access Control (RBAC):** Distinct permission tiers for Standard Users and Administrators.
* **Complex Entity Mapping:** Handles advanced relational data mapping (One-To-Many, Many-To-One) using JPA/Hibernate for Posts, Comments, Albums, and Photos.
* **Cloud Database Integration:** Connected to a remote Aiven MySQL 8 cloud instance for production-simulated data persistence.
* **Data Transfer Objects (DTOs):** Strict separation of internal database entities and external API payloads to prevent over-posting and secure sensitive data.

## Technology Stack

* **Language:** Java 11
* **Framework:** Spring Boot (MVC, Data JPA, Security)
* **Database:** MySQL 8 (Hosted via Aiven Cloud)
* **Build Tool:** Apache Maven
* **Authentication:** JWT (JSON Web Tokens)
* **Utilities:** Lombok (for boilerplate reduction), Jackson (for JSON serialization)

##  Architectural Pattern

This application utilizes a **Modular Monolith** architecture, strictly adhering to SOLID principles and clean separation of concerns:
1. **Controller Layer:** Handles incoming HTTP requests, validates JSON payloads, and manages HTTP status codes.
2. **Service Layer:** Houses the core business logic, decoupled from the web layer.
3. **Repository Layer:** Manages database interactions using Spring Data JPA interfaces.
4. **Security Layer:** Intercepts requests to validate JWT signatures and authorize user roles.

##  Local Setup & Installation

**Prerequisites:** Java 11 (JDK), Maven, and an active MySQL 8 instance.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/advanced-blog-rest-api.git](https://github.com/yourusername/advanced-blog-rest-api.git)