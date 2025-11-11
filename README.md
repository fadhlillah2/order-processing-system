# Order Processing System

A robust and scalable Spring Boot REST API for comprehensive order management, enabling seamless handling of customers, products, and orders with advanced features like order processing workflows and stock management.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [Configuration](#configuration)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The Order Processing System is an enterprise-grade REST API built with Spring Boot that provides a complete solution for managing the order lifecycle. It handles complex relationships between customers, products, and orders while maintaining data integrity and providing robust error handling. The system is designed to handle order processing workflows and manage stock availability across multiple products per order.

### Key Capabilities:
- **Customer Management**: Create, read, and update customer profiles
- **Product Catalog**: Manage product inventory with stock levels
- **Order Processing**: Create and manage complex orders with multiple products
- **Relationship Management**: Handle one-to-many and many-to-many relationships
- **Stock Management**: Track and validate product availability
- **Error Handling**: Comprehensive exception handling with meaningful error messages
- **Data Validation**: Input validation to ensure data integrity
- **Docker Support**: Easy deployment with Docker and Docker Compose

---

## Key Features

✨ **Multi-Entity Management**
- Manage customers with detailed profiles
- Maintain product catalogs with inventory tracking
- Create and manage complex orders

🔗 **Advanced Relationships**
- One-to-Many: Customers to Orders
- Many-to-Many: Orders to Products

⚙️ **Order Processing Workflow**
- Create orders with validation
- Handle stock availability checks
- Process order failures gracefully

🛡️ **Enterprise-Grade Quality**
- Global exception handling
- Data validation at multiple layers
- Structured error responses
- RESTful API design

🐳 **Modern Deployment**
- Containerized with Docker
- Docker Compose orchestration
- PostgreSQL database integration

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | Spring Boot 2.7.12 |
| **Language** | Java 8 |
| **Database** | PostgreSQL 13 |
| **ORM** | Hibernate / Spring Data JPA |
| **Build Tool** | Maven 3.6+ |
| **Containerization** | Docker & Docker Compose |
| **Utilities** | Lombok |

---

## System Architecture

This application uses a **layered architecture pattern** for clean separation of concerns and maintainability:

```
┌─────────────────────────────────────┐
│    API Layer (Controllers)          │
│  - CustomerController               │
│  - ProductController                │
│  - OrderController                  │
└────────────────┬────────────────────┘
                 │
┌────────────────▼────────────────────┐
│    Business Logic Layer (Services)  │
│  - CustomerService                  │
│  - ProductService                   │
│  - OrderService                     │
└────────────────┬────────────────────┘
                 │
┌────────────────▼────────────────────┐
│    Data Access Layer (Repositories) │
│  - CustomerRepository               │
│  - ProductRepository                │
│  - OrderRepository                  │
└────────────────┬────────────────────┘
                 │
┌────────────────▼────────────────────┐
│    Database Layer (PostgreSQL)      │
│  - Entities with JPA Annotations    │
│  - Hibernate ORM Mapping            │
└─────────────────────────────────────┘
```

**Key Components:**
- **Entity Layer**: JPA-annotated classes (Customer, Product, Order) mapping to database tables
- **DTO Layer**: Data Transfer Objects for request/response handling
- **Exception Handling**: Global exception handler for consistent error responses
- **Spring Data JPA**: Reduces boilerplate code for database operations

---

## Project Structure

```
order-processing-system/
├── src/main/java/com/kipas/miniprojectrestapi/
│   ├── controllers/              # REST API endpoints
│   │   ├── CustomerController
│   │   ├── ProductController
│   │   └── OrderController
│   ├── services/                 # Business logic
│   │   ├── CustomerService
│   │   ├── ProductService
│   │   └── OrderService
│   ├── repositories/             # Data access
│   │   ├── CustomerRepository
│   │   ├── ProductRepository
│   │   └── OrderRepository
│   ├── entities/                 # JPA entities
│   │   ├── Customer
│   │   ├── Product
│   │   └── Order
│   ├── dtos/                     # Data Transfer Objects
│   │   ├── request/
│   │   └── response/
│   ├── exceptions/               # Custom exceptions
│   │   ├── ResourceNotFoundException
│   │   ├── OutOfStockException
│   │   └── GlobalExceptionHandler
│   └── MiniProjectRestApiApplication.java  # Entry point
├── src/main/resources/
│   └── application.properties    # Configuration
├── src/test/                     # Unit & Integration tests
├── docker-compose.yml            # Docker orchestration
├── Dockerfile                    # Container image
├── pom.xml                       # Maven dependencies
└── README.md                     # This file
```

---

## Prerequisites

To run this project, you need the following tools:

- **Java Development Kit (JDK)** 8 or higher
- **Maven** 3.6 or later
- **PostgreSQL** 13+ (or use Docker)
- **Docker** (recommended for database setup)
- **Git** (for cloning the repository)


## Getting Started

### Quick Start with Docker (Recommended)

The easiest way to get the application running is with Docker Compose, which sets up both the Spring Boot application and PostgreSQL database.

```bash
# 1. Clone the repository
git clone https://github.com/fadhlillah2/order-processing-system.git
cd order-processing-system

# 2. Start services with Docker Compose
docker compose up --build
```

Your application will be available at `http://localhost:8080`

Database credentials:
- **Host**: `db`
- **Port**: `5432`
- **Database**: `test`
- **Username**: `postgres`
- **Password**: `secret`

### Local Development Setup

If you prefer to run locally without Docker:

#### 1. Clone the Repository
```bash
git clone https://github.com/fadhlillah2/order-processing-system.git
cd order-processing-system
```

#### 2. Setup PostgreSQL Database
```bash
# Install PostgreSQL 13+
# Create a database and set credentials:
createdb test
```

#### 3. Configure Application Properties
Update `src/main/resources/application.properties` with your database credentials:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/test
spring.datasource.username=postgres
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
```

#### 4. Build the Project
```bash
mvn clean install
```

#### 5. Run the Application
```bash
mvn spring-boot:run
```

The application will start at `http://localhost:8080`

---

## Configuration

### Environment Variables

When using Docker, the application reads from environment variables defined in `docker-compose.yml`:

| Variable | Description | Default |
|----------|-------------|---------|
| `SPRING_DATASOURCE_URL` | Database connection URL | `jdbc:postgresql://db:5432/test` |
| `SPRING_DATASOURCE_USERNAME` | Database username | `postgres` |
| `SPRING_DATASOURCE_PASSWORD` | Database password | `secret` |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | Hibernate DDL mode | `update` |

### Application Properties

Key configuration options in `application.properties`:

```properties
# Server
server.port=8080

# Database
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect

# JPA/Hibernate
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.format_sql=true
```

---

## Development

### Running Tests

```bash
mvn test
```

### Code Quality

The project follows Spring Boot best practices:
- Clean layered architecture for separation of concerns
- Comprehensive exception handling with `GlobalExceptionHandler`
- Input validation at service layer
- RESTful API design principles
- Lombokdependency injection via constructor

### Building

```bash
# Clean build
mvn clean build

# Build without running tests
mvn clean install -DskipTests
```

### IDE Setup

**IntelliJ IDEA**:
1. Import project as Maven project
2. Enable annotation processing for Lombok
3. Set Java SDK to 8+

**Eclipse**:
1. Import as Existing Maven Project
2. Install Lombok plugin
3. Enable annotation processing

---

## Contributing

Contributions are welcome! To contribute:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Contribution Guidelines

- Follow Spring Boot conventions and best practices
- Maintain the existing code style
- Write clear, descriptive commit messages
- Update documentation for new features
- Ensure all tests pass before submitting PR
- Add tests for new functionality

## API Endpoints

### Customer Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/customers` | Create a new customer |
| GET | `/api/v1/customers/{customerId}` | Get customer by ID |
| PUT | `/api/v1/customers/{customerId}` | Update customer details |
| GET | `/api/v1/customers` | List all customers |
| DELETE | `/api/v1/customers/{customerId}` | Delete a customer |

### Product Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/products` | Create a new product |
| GET | `/api/v1/products/{productId}` | Get product by ID |
| PUT | `/api/v1/products/{productId}` | Update product details |
| GET | `/api/v1/products` | List all products |
| DELETE | `/api/v1/products/{productId}` | Delete a product |

### Order Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/orders` | Create a new order |
| GET | `/api/v1/orders/{orderId}` | Get order by ID |
| GET | `/api/v1/orders` | List all orders |
| PUT | `/api/v1/orders/{orderId}` | Update order |
| DELETE | `/api/v1/orders/{orderId}` | Cancel an order |

### Example Requests

**Create a Customer**
```json
POST /api/v1/customers
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "1234567890"
}
```

**Create a Product**
```json
POST /api/v1/products
Content-Type: application/json

{
  "name": "Laptop",
  "price": 999.99,
  "stock": 50
}
```

**Create an Order**
```json
POST /api/v1/orders
Content-Type: application/json

{
  "customerId": 1,
  "productIds": [1, 2, 3],
  "quantities": [2, 1, 5]
}
```

### API Documentation

For detailed API documentation with request/response examples, visit:
[Postman API Documentation](https://documenter.getpostman.com/view/13737145/2s93si1VE8)

---

## Built With

- **[Spring Boot](https://spring.io/projects/spring-boot)** - Modern Java web framework
- **[Spring Data JPA](https://spring.io/projects/spring-data-jpa)** - Simplified data access layer
- **[Hibernate](https://hibernate.org/)** - Enterprise-grade ORM framework
- **[PostgreSQL](https://www.postgresql.org/)** - Robust relational database
- **[Maven](https://maven.apache.org/)** - Build and dependency management
- **[Lombok](https://projectlombok.org/)** - Reduce boilerplate code
- **[Docker](https://www.docker.com/)** - Containerization and deployment

---

## Best Practices Implemented

✅ **Architecture**
- Layered architecture for clear separation of concerns
- RESTful API design principles
- Single Responsibility Principle (SRP)

✅ **Error Handling**
- Global exception handling with `GlobalExceptionHandler`
- Custom exceptions (`ResourceNotFoundException`, `OutOfStockException`)
- Meaningful error messages for clients

✅ **Data Management**
- Input validation at service layer
- JPA annotations for entity relationships
- Transaction management
- Database constraints enforcement

✅ **Code Quality**
- Lombok annotations to reduce boilerplate
- Constructor-based dependency injection
- Clean code practices
- Comprehensive documentation

---

## Troubleshooting

### Docker Issues

**Port already in use**
```bash
# Find and kill process using port 8080
lsof -ti:8080 | xargs kill -9

# Or use different port
docker run -p 8090:8080 ...
```

### Database Connection Issues

**Connection refused**
- Ensure PostgreSQL is running
- Verify credentials in `application.properties`
- Check database name and port

**Migration errors**
- Check `spring.jpa.hibernate.ddl-auto` property
- Ensure proper SQL dialect is set
- Review Hibernate log messages

---

## Support

For questions or issues:
- Check the [API Documentation](https://documenter.getpostman.com/view/13737145/2s93si1VE8)
- Review the [Project Issues](https://github.com/fadhlillah2/order-processing-system/issues)
- Refer to [Spring Boot Documentation](https://spring.io/projects/spring-boot)

---

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.
