# Authentication and Security

## 1. Security Overview

Qaryati implements authentication, authorization, password protection, request validation, and audit logging to protect application resources and maintain data integrity.

## 2. JWT Authentication

The system uses JSON Web Tokens (JWT) for token-based authentication.

Authentication workflow:

1. The user submits login credentials.
2. The server validates the credentials.
3. A JWT access token is generated upon successful authentication.
4. The client includes the token in protected requests.
5. Authentication middleware validates the token before granting access.

Authorization header:

Authorization: Bearer YOUR_ACCESS_TOKEN

## 3. Password Security

Qaryati uses bcrypt to hash user passwords.

- Passwords are not stored as plain text.
- Password hashes are stored in the database.
- User credentials are verified during authentication.

## 4. Role-Based Access Control (RBAC)

The system supports three application roles:

| Permission | VIEWER | EDITOR | ADMIN |
|---|---|---|---|
| Read public records | Yes | Yes | Yes |
| Create managed records | No | Yes | Yes |
| Update managed records | No | Yes | Yes |
| Delete protected records | No | No | Yes |
| Verify or reject villages | No | No | Yes |

Exact permissions depend on the endpoint-specific authorization rules.

## 5. Authentication and Authorization Middleware

Middleware is responsible for:

- Extracting authentication tokens.
- Validating JWT tokens.
- Identifying authenticated users.
- Checking user roles.
- Rejecting unauthorized requests.
- Protecting restricted API operations.

## 6. HTTP Security Responses

| Status Code | Description |
|---|---|
| 401 Unauthorized | Missing or invalid authentication |
| 403 Forbidden | Insufficient permissions |
| 400 Bad Request | Invalid request data |

## 7. SQL Injection Protection

Qaryati uses Prisma ORM and parameterized SQL queries to reduce SQL injection risks.

User-provided values are passed as query parameters.

Sorting fields are selected from an approved whitelist rather than directly inserting unchecked user input into SQL statements.

## 8. Environment Variable Security

Sensitive configuration values are managed through environment variables.

Examples include:

- DATABASE_URL
- JWT_SECRET
- POSTGRES_PASSWORD
- PORT

The repository provides a .env.example template.

Real credentials and secret keys must not be committed to GitHub.

## 9. Audit Logging

Audit logs provide accountability by tracking modifications to managed records.

Recorded information includes:

- Responsible user.
- Operation type.
- Entity type.
- Entity identifier.
- Previous values.
- Updated values.
- Timestamp.

Database transactions are used in supported operations to maintain consistency between data modifications and audit records.

## 10. Village Verification System

Village records support three verification statuses:

- DRAFT
- VERIFIED
- REJECTED

Only administrators can verify or reject village records.

Supported modifications reopen verified villages to DRAFT to allow further review.

Verification decisions and associated changes are recorded through audit logging.

## 11. Security Testing

Automated regression tests cover:

- Unauthorized requests.
- Missing authentication.
- VIEWER access restrictions.
- EDITOR restrictions on protected operations.
- ADMIN authorization checks.
- Invalid request identifiers.

The latest documented test execution reported 114 successful automated tests, including 74 additional RBAC regression checks.

These tests do not represent complete database-backed testing of every endpoint.

## 12. Future Security Improvements

Potential improvements include:

- HTTPS enforcement in production.
- More extensive request validation.
- Production-specific CORS configuration.
- Centralized security monitoring.
- Expanded database integration testing.
- Further deployment hardening.

## Navigation

[Back to Home](Home)