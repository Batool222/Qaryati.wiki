# System Architecture

## 1. Architecture Overview

Qaryati follows a Modular Layered Architecture that separates application responsibilities into independent layers.

This architecture improves maintainability, testability, code organization, and future extensibility.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A[Client / API Consumer] --> B[Express Routes]
    B --> C[Middleware]
    C --> D[Controllers]
    D --> E[Services]
    E --> F[Prisma ORM]
    E --> G[Parameterized SQL]
    E --> H[Geocoding Service]
    F --> I[(PostgreSQL)]
    G --> I
    H --> J[OpenStreetMap Nominatim API]
```

## 3. Architecture Layers

| Layer | Responsibility |
|---|---|
| Routes | Define REST API endpoints |
| Middleware | Authentication, authorization, and request processing |
| Controllers | Handle HTTP requests and responses |
| Services | Implement business logic and database operations |
| Database Layer | Manage database access and transactions |
| External Integration | Communicate with external geocoding services |

## 4. Request Lifecycle

1. The client sends an HTTP request.
2. Express routes direct the request to the appropriate endpoint.
3. Middleware processes security and access requirements.
4. The controller handles the request.
5. The service executes the business logic.
6. The database layer retrieves or modifies data when required.
7. The controller returns an HTTP response to the client.

## 5. Architecture Justification

The Modular Layered Architecture was selected for the following reasons:

- Separation of Concerns: Each layer has a specific responsibility.
- Maintainability: Components can be modified independently.
- Testability: Individual modules can be tested separately.
- Extensibility: New features can be added without redesigning the entire system.
- Security: Authentication and authorization are managed through middleware.
- Reusability: Business logic can be reused across different endpoints.

## 6. Database Access Strategy

Qaryati combines two database access approaches:

- Prisma ORM for structured database operations and transactions.
- Parameterized native SQL for optimized village listing, searching, filtering, sorting, and pagination.

This hybrid approach balances development maintainability and database query performance.

## 7. External Service Integration

The geocoding service is isolated from the core application logic.

It communicates with OpenStreetMap Nominatim and implements caching, request throttling, timeouts, and error handling.

## 8. Cross-Cutting Concerns

- JWT Authentication
- Role-Based Access Control
- Request Validation
- Error Handling
- Audit Logging
- Database Transactions

## 9. Additional Documentation

[Architecture Documentation](https://github.com/Batool222/Qaryati/tree/main/docs)

[Back to Home](Home)