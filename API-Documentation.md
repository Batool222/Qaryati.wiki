# API Documentation

## 1. API Overview

Qaryati provides RESTful APIs for managing and retrieving structured information about Palestinian villages.

The API uses HTTP methods, JSON request and response formats, and JWT-based authentication for protected operations.

API Version: /api/v1

## 2. HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Create new records |
| PATCH | Update existing records |
| DELETE | Delete records |

## 3. Authentication Endpoints

| Method | Endpoint |
|---|---|
| POST | /api/v1/auth/register |
| POST | /api/v1/auth/login |

Protected endpoints require a valid JWT token.

Authorization: Bearer YOUR_ACCESS_TOKEN

## 4. Village Management Endpoints

| Method | Endpoint |
|---|---|
| GET | /api/v1/villages |
| POST | /api/v1/villages |
| GET | /api/v1/villages/{id} |
| PATCH | /api/v1/villages/{id} |
| DELETE | /api/v1/villages/{id} |
| PATCH | /api/v1/villages/{id}/verification |

## 5. Village Resource Endpoints

The following endpoints support GET and POST operations.

| Resource | Endpoint |
|---|---|
| Population | /api/v1/villages/{villageId}/populations |
| History | /api/v1/villages/{villageId}/history |
| Landmarks | /api/v1/villages/{villageId}/landmarks |
| Agriculture | /api/v1/villages/{villageId}/agriculture |
| Facilities | /api/v1/villages/{villageId}/facilities |
| Village Names | /api/v1/villages/{villageId}/names |
| Village Relationships | /api/v1/villages/{villageId}/relationships |
| Cultural Heritage | /api/v1/villages/{villageId}/cultural-heritage |

## 6. Individual Resource Endpoints

| Methods | Endpoint |
|---|---|
| PATCH, DELETE | /api/v1/populations/{id} |
| GET, PATCH, DELETE | /api/v1/history/{id} |
| GET, PATCH, DELETE | /api/v1/landmarks/{id} |
| GET, PATCH, DELETE | /api/v1/agriculture/{id} |
| GET, PATCH, DELETE | /api/v1/facilities/{id} |
| GET, PATCH, DELETE | /api/v1/village-names/{id} |
| GET, PATCH, DELETE | /api/v1/village-relationships/{id} |
| GET, PATCH, DELETE | /api/v1/cultural-heritage/{id} |

## 7. Information Sources

| Method | Endpoint |
|---|---|
| GET | /api/v1/sources |
| POST | /api/v1/sources |
| GET | /api/v1/sources/{id} |
| PATCH | /api/v1/sources/{id} |
| DELETE | /api/v1/sources/{id} |

## 8. External Integration and Health Check

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/v1/geo/search | Geographic location search |
| GET | /api/v1/health | Application health status |

## 9. Search, Filtering, and Pagination

The village listing endpoint supports:

| Parameter | Purpose |
|---|---|
| search | Search village information |
| governorate | Filter by governorate |
| sortBy | Select a sorting field |
| order | Select ascending or descending order |
| page | Select the page number |
| limit | Control the number of results per page |

The maximum supported page size is 100.

Example request:

GET /api/v1/villages?page=1&limit=10&sortBy=nameArabic&order=asc

## 10. HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 400 | Invalid request |
| 401 | Authentication required or invalid credentials |
| 403 | Insufficient permissions |
| 404 | Resource not found |
| 500 | Internal server error |
| 503 | External service unavailable |

## 11. API Security

The API implements:

- JWT authentication.
- Role-Based Access Control.
- Request validation.
- Parameterized SQL queries.
- Audit logging.
- Environment-based configuration.

Supported application roles:

- ADMIN
- EDITOR
- VIEWER

## 12. External API Integration

Qaryati integrates with OpenStreetMap Nominatim to retrieve geographical location information.

The integration includes:

- 24-hour response caching.
- Request throttling.
- 8-second request timeout.
- Provider attribution.
- Error handling.

## 13. OpenAPI Documentation

The project includes an OpenAPI specification describing API endpoints, request parameters, security requirements, and response structures.

[View OpenAPI Specification](https://github.com/Batool222/Qaryati/blob/main/docs/openapi.yaml)

## Navigation

[Back to Home](Home)