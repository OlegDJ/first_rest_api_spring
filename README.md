# 🐤 First REST API Sping 🛒
> _A small Spring Boot REST API for creating, reading, updating and deleting products._

## 👁️ Overview
First Rest API is a backend-only Spring Boot application built with Spring Web, Spring Data JPA and an in-memory H2 database. It follows a layered structure (controller, service, repository, mapper) and documents itself with Swagger UI.

## ✨ Features
| Feature | Description |
| - | - |
| **CRUD for products** | Create, find (one or all), update and delete products via `/api/v1/products`. |
| **Error handling** | A missing product returns `404` with a clear JSON message. |
| **Swagger UI** | Interactive API documentation and testing in the browser. |
| **H2 console** | Web view of the in-memory database. |

## 🛠️ Usage
1. Start the application and open Swagger UI at `http://localhost:8080/swagger-ui/index.html` (or use Postman).
2. Send requests to `http://localhost:8080/api/v1/products`, for example `POST` with `{"name": "First product"}`.
3. Inspect the data in the H2 console at `http://localhost:8080/console` using the JDBC URL `jdbc:h2:mem:testdb`.

## 📦 Installation
1. Install Java 17 or newer and Maven (or use the included `mvnw` wrapper).
2. Clone the repository and open the project folder.
3. Run `./mvnw spring-boot:run`, or run `FirstRestApiSpringApplication` from your IDE.

## 📃 License
Distributed under **MIT License**. See [LICENSE](LICENSE) for more information. Overall, one is allowed to use, copy, modify, distribute, etc. the application and its source code in any way.