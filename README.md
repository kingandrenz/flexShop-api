# FlexShop API — E-commerce Backend

A RESTful e-commerce backend application built with Java 21 and Spring Boot. The application provides user authentication, product and category management, customer ordering, and administrative order processing.

The project demonstrates backend development concepts including REST API design, JWT-based authentication, role-based authorization, relational database persistence, DTO mapping, validation, and service-layer business logic.

## Project Overview

FlexShop API provides backend functionality for an e-commerce application, supporting two primary user roles: customers and administrators.

### Core Features

- **User Authentication:** User registration and login using JWT authentication.
- **Password Security:** Password hashing using BCrypt.
- **Role-Based Authorization:** Separate USER and ADMIN access permissions.
- **Product Management:** Create, retrieve, update, delete, and search products.
- **Category Management:** Organise products into categories.
- **Product Search:** Search products by keyword and filter by category.
- **Order Management:** Customers can create orders and retrieve their order history.
- **Order Processing:** Administrators can retrieve orders and update their processing status.
- **Input Validation:** Request validation using Jakarta Bean Validation.
- **API Documentation:** Interactive API documentation using Swagger UI and OpenAPI.

## Technology Stack

| Category | Technology |
|---|---|
| Language | Java 21 |
| Backend Framework | Spring Boot 3.5.3 |
| API Development | Spring Web, REST |
| Security | Spring Security |
| Authentication | JSON Web Tokens (JWT) |
| Password Encryption | BCrypt |
| ORM | Spring Data JPA, Hibernate |
| Database | PostgreSQL |
| Testing Database | H2 |
| Object Mapping | MapStruct 1.6.3 |
| Boilerplate Reduction | Lombok |
| API Documentation | Springdoc OpenAPI 2.8.6 |
| Validation | Jakarta Bean Validation |
| Build Tool | Maven |
| Testing Framework | JUnit 5, Mockito, Spring Boot Test |
| Version Control | Git, GitHub |

## Application Architecture

The application follows a layered architecture that separates HTTP request handling, business logic, data persistence, and object mapping.

```text
src/main/java/com/flexteck/flexshop/
│
├── config/
│   ├── JwtAuthenticationFilter.java
│   ├── OpenApiConfig.java
│   └── SecurityConfig.java
│
├── controller/
│   ├── AuthController.java
│   ├── ProductController.java
│   ├── CategoryController.java
│   ├── OrderController.java
│   └── AdminOrderController.java
│
├── dto/
│   ├── request/
│   └── response/
│
├── entity/
│   ├── AppUser.java
│   ├── Category.java
│   ├── Product.java
│   ├── CustomerOrder.java
│   └── OrderItem.java
│
├── enums/
│   ├── OrderStatus.java
│   └── Role.java
│
├── exception/
│   ├── DuplicateResourceException.java
│   ├── ErrorResponse.java
│   ├── GlobalExceptionHandler.java
│   ├── InvalidCredentialsException.java
│   └── ResourceNotFoundException.java
│
├── mapper/
│   ├── CategoryMapper.java
│   ├── OrderMapper.java
│   └── ProductMapper.java
│
├── repository/
│   ├── AppUserRepository.java
│   ├── CategoryRepository.java
│   ├── CustomerOrderRepository.java
│   ├── OrderItemRepository.java
│   └── ProductRepository.java
│
├── service/
│   ├── AdminOrderService.java
│   ├── AuthService.java
│   ├── CategoryService.java
│   ├── CustomUserDetailsService.java
│   ├── JwtService.java
│   ├── OrderService.java
│   └── ProductService.java
│
└── FlexshopApplication.java
```

### Architectural Responsibilities

- **Controller Layer:** Exposes REST endpoints and handles incoming HTTP requests.
- **Service Layer:** Implements business operations, authentication, product management, and order processing.
- **Repository Layer:** Handles database access through Spring Data JPA.
- **Entity Layer:** Defines the application's persistent domain models.
- **DTO Layer:** Separates incoming request data and outgoing API responses from database entities.
- **Mapper Layer:** Uses MapStruct to convert entities into response DTOs.
- **Configuration Layer:** Defines security, JWT filtering, and OpenAPI configuration.
- **Exception Layer:** Provides centralised application exception handling.

## Authentication and Security

FlexShop implements stateless authentication using Spring Security and JSON Web Tokens.

### Authentication Flow

1. A user registers through the registration endpoint.
2. The password is hashed using BCrypt before persistence.
3. The user logs in using their email and password.
4. The application verifies the supplied credentials.
5. A signed JWT is generated and returned to the client.
6. Subsequent protected requests include the JWT in the Authorization header.
7. A custom JWT authentication filter validates the token and establishes the authenticated security context.

### User Roles

| Role | Permissions |
|---|---|
| USER | Browse products, view categories, create orders, retrieve personal orders |
| ADMIN | Manage products and categories, access administrative order operations |

### Security Implementation

- BCrypt password hashing.
- JWT token generation and validation.
- Stateless Spring Security configuration.
- Custom JWT authentication filter.
- Role-based endpoint authorization.
- Protected customer order operations.

## REST API Endpoints

Base URL for local development:

```text
http://localhost:8080
```

### 1. Authentication Endpoints

Base path: `/api/auth`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/auth/register` | Register a new user | Public |
| POST | `/api/auth/login` | Authenticate a user | Public |
| GET | `/api/auth/me` | Retrieve authenticated user profile | Authenticated |

### 2. Product Management

Base path: `/api/products`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/products` | Create a product | ADMIN |
| GET | `/api/products` | Retrieve all products | Public |
| GET | `/api/products/{id}` | Retrieve product by ID | Public |
| PUT | `/api/products/{id}` | Update product | ADMIN |
| DELETE | `/api/products/{id}` | Delete product | ADMIN |
| GET | `/api/products/category/{categoryId}` | Filter products by category | Public |
| GET | `/api/products/search?keyword=value` | Search products by keyword | Public |

### 3. Category Management

Base path: `/api/categories`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/categories` | Create category | ADMIN |
| GET | `/api/categories` | Retrieve all categories | Public |
| GET | `/api/categories/{id}` | Retrieve category by ID | Public |
| PUT | `/api/categories/{id}` | Update category | ADMIN |
| DELETE | `/api/categories/{id}` | Delete category | ADMIN |

### 4. Customer Order Management

Base path: `/api/orders`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/orders` | Create a customer order | USER / ADMIN |
| GET | `/api/orders/my-orders` | Retrieve authenticated user's orders | Authenticated |
| GET | `/api/orders/{orderId}` | Retrieve an individual customer order | Authenticated, owner checked |

### 5. Administrative Order Management

Base path: `/api/admin/orders`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/admin/orders` | Retrieve all customer orders |
| GET | `/api/admin/orders/{id}` | Retrieve an order by ID |
| PATCH | `/api/admin/orders/{id}/status` | Update order status |

These endpoints require authentication. The current security configuration explicitly restricts the GET operations to ADMIN; the PATCH operation's role restriction needs further review.

## Order Processing Workflow

The application supports the following order statuses:

```text
PENDING
   |
   ├── CONFIRMED
   |      |
   |      └── PROCESSING
   |               |
   |               └── SHIPPED
   |                       |
   |                       └── DELIVERED
   |
   └── CANCELLED
```

The application validates permitted status transitions and prevents changes to delivered or cancelled orders.

## Example API Requests

### Register a User

```http
POST /api/auth/register
Content-Type: application/json
```

```json
{
  "username": "anthony",
  "email": "anthony@example.com",
  "password": "your-password"
}
```

### Login

```http
POST /api/auth/login
Content-Type: application/json
```

```json
{
  "email": "anthony@example.com",
  "password": "your-password"
}
```

The successful response contains the authentication token.

### Create a Product

```http
POST /api/products
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: application/json
```

```json
{
  "name": "Wireless Headphones",
  "description": "Wireless Bluetooth headphones",
  "price": 45000.00,
  "stockQuantity": 20,
  "categoryId": 1
}
```

This endpoint requires ADMIN authorization.

### Create an Order

```http
POST /api/orders
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: application/json
```

```json
{
  "items": [
    {
      "productId": 1,
      "quantity": 2
    }
  ]
}
```

The application calculates the order total using the product prices and requested quantities.

### Update Order Status

```http
PATCH /api/admin/orders/1/status
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: application/json
```

```json
{
  "status": "CONFIRMED"
}
```

## Database Design

The application uses PostgreSQL for relational data persistence and Spring Data JPA for database interaction.

### Core Entities

| Entity | Responsibility |
|---|---|
| AppUser | Stores user credentials, email and role |
| Product | Stores product details, price and stock quantity |
| Category | Groups related products |
| CustomerOrder | Represents a customer purchase |
| OrderItem | Represents individual products and quantities within an order |

### Entity Relationships

- A category can contain multiple products.
- A customer can create multiple orders.
- An order contains multiple order items.
- Each order item references a product.
- Each order belongs to an authenticated user.

Order items retain their unit price when created, allowing the order total to be calculated from the recorded item prices and quantities.

## API Documentation

The application uses Springdoc OpenAPI to generate interactive API documentation.

After starting the application locally, access:

**Swagger UI**

```text
http://localhost:8080/swagger-ui/index.html
```

**OpenAPI Specification**

```text
http://localhost:8080/v3/api-docs
```

The Swagger documentation includes the available API operations and JWT Bearer authentication configuration.

## Running the Application Locally

### Prerequisites

- Java 21 or later
- PostgreSQL
- Git
- Internet connection for Maven dependency downloads

### 1. Clone the Repository

```bash
git clone https://github.com/kingandrenz/flexShop-api.git
```

### 2. Navigate to the Project

```bash
cd flexShop-api
```

### 3. Configure Environment Variables

The application imports an optional `.env` file from the project root.

Create a `.env` file:

```env
DB_URL=jdbc:postgresql://localhost:5432/flexshop
DB_USERNAME=postgres
DB_PASSWORD=your_database_password
DB_DRIVER_CLASS_NAME=org.postgresql.Driver

JWT_SECRET=your_base64_encoded_signing_key
JWT_EXPIRATION=86400000

SERVER_PORT=8080
```

Replace the placeholder values with your local configuration.

**Important:** Never commit your actual `.env` file, database credentials or JWT signing key to GitHub.

### 4. Create the PostgreSQL Database

Create a database named:

```sql
CREATE DATABASE flexshop;
```

Ensure your PostgreSQL credentials match the values configured in `.env`.

### 5. Run the Application

Using the Maven wrapper:

**Linux / macOS**

```bash
./mvnw spring-boot:run
```

**Windows**

```bash
mvnw.cmd spring-boot:run
```

The application starts on port `8080` by default.

### 6. Access Swagger UI

```text
http://localhost:8080/swagger-ui/index.html
```

## Running Tests

The project uses JUnit 5, Mockito and Spring Boot Test.

The test configuration uses an in-memory H2 database with PostgreSQL compatibility mode.

Run the automated tests:

**Linux / macOS**

```bash
./mvnw test
```

**Windows**

```bash
mvnw.cmd test
```

Current automated tests cover authentication login behaviour, including successful authentication, incorrect password handling, and application context loading.

## Configuration

The application uses environment-based configuration for database connectivity, server settings and JWT authentication.

| Variable | Purpose |
|---|---|
| `DB_URL` | PostgreSQL JDBC connection URL |
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password |
| `DB_DRIVER_CLASS_NAME` | Database driver; defaults to PostgreSQL |
| `JWT_SECRET` | Base64-encoded JWT signing key |
| `JWT_EXPIRATION` | JWT expiration duration in milliseconds |
| `SERVER_PORT` | Application port; defaults to 8080 |

## Future Improvements

Potential areas for further development include:

- Expanded automated test coverage across controllers and services.
- Database migration management.
- Product inventory adjustment during order processing.
- Payment gateway integration.
- Pagination and sorting for product and order listings.
- Improved administrative authorization and security testing.
- CI/CD automation.
- Containerised deployment using Docker.

## Author

**Anthony Kanu**

Java Backend Developer | Software Engineer

- GitHub: https://github.com/kingandrenz
- LinkedIn: https://www.linkedin.com/in/flexteck/

---

*Building reliable backend systems, one project at a time.*
