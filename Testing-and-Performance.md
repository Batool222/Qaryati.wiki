# Testing and Performance

## 1. Testing Overview

Qaryati uses automated testing, manual database integration testing, and performance testing to evaluate application reliability, security, and efficiency.

## 2. Testing Tools

| Tool | Purpose |
|---|---|
| Vitest | Automated testing framework |
| Supertest | HTTP API testing |
| Grafana k6 | Load and performance testing |
| PostgreSQL | Database integration testing |

## 3. Automated Testing

The automated test suite covers:

- Application health checks.
- Unknown API endpoints.
- Authentication requirements.
- Role-based access restrictions.
- Invalid resource identifiers.
- Request validation.
- Unauthorized resource modifications.
- Geocoding service behavior.

## 4. Automated Test Results

The documented test execution on November 30, 2026, reported the following results:

| Metric | Result |
|---|---|
| Test Files | 6 |
| Original Test Cases | 40 |
| Additional RBAC Tests | 74 |
| Total Tests | 114 |
| Passed Tests | 114 |
| Failed Tests | 0 |
| Success Rate | 100% |

## 5. Manual Database Integration Testing

Manual PostgreSQL-backed integration tests were performed for:

- Village creation and updating.
- Village verification and reopening.
- Audit log generation.
- Cultural heritage CRUD operations.
- Automatic reopening of verified villages after cultural heritage modifications.

These tests complement the automated test suite.

## 6. Performance Testing

Grafana k6 was used to evaluate API performance under concurrent workloads.

The performance testing process includes:

- Read-heavy workloads.
- Authenticated write operations.
- Village listing benchmarks.
- Response time measurement.
- Request throughput measurement.
- HTTP request failure monitoring.

## 7. Identified Performance Problem

The initial village listing implementation retrieved all village records from PostgreSQL and performed filtering, sorting, and pagination at the application level using JavaScript.

This approach caused unnecessary data retrieval and increased response times as the dataset grew.

## 8. Performance Optimization

The optimized implementation performs filtering, sorting, and pagination directly in PostgreSQL using parameterized SQL queries.

The optimization uses:

- WHERE
- ORDER BY
- LIMIT
- OFFSET
- Database indexes
- Whitelisted sorting fields

This reduces unnecessary data transfer and application-level processing.

## 9. Benchmark Configuration

| Parameter | Value |
|---|---|
| Dataset | 10,000 synthetic village records |
| Testing Tool | Grafana k6 |
| Test Duration | 40 seconds |
| Maximum Virtual Users | 10 |
| Iteration Delay | 1 second |

The same workload configuration was used before and after optimization.

## 10. Performance Results

| Metric | Before Optimization | After Optimization |
|---|---|---|
| Average Response Time | 500.03 ms | 4.95 ms |
| p95 Latency | 864.69 ms | 6.45 ms |
| Throughput | 3.76 req/s | 5.49 req/s |
| HTTP Request Failures | 0% | 0% |

## 11. Performance Improvement

- Average response time decreased by approximately 99.01%.
- p95 latency decreased by approximately 99.25%.
- Request throughput increased by approximately 46%.
- Both listing benchmarks recorded zero HTTP request failures.

These results demonstrate the effectiveness of database-level query optimization under the tested conditions.

## 12. Testing and Benchmark Evidence

The repository contains performance scripts, benchmark results, and automated testing configuration.

- [Performance Directory](https://github.com/Batool222/Qaryati/tree/main/performance)
- [Before Optimization Results](https://github.com/Batool222/Qaryati/blob/main/performance/list-10k-before.json)
- [After Optimization Results](https://github.com/Batool222/Qaryati/blob/main/performance/list-10k-after.json)
- [Project README](https://github.com/Batool222/Qaryati/blob/main/README.md)

## 13. Reproducing Automated Tests

Install project dependencies:

    npm install

Build the project:

    npm run build

Execute automated tests:

    npm test

## 14. Testing Limitations

- Automated tests primarily cover HTTP guards, validation, authentication, and authorization.
- Manual database integration tests cover selected workflows rather than every endpoint.
- Performance results depend on hardware, dataset size, and workload configuration.
- The measured throughput does not represent the maximum capacity of the system.

## 15. Conclusion

Qaryati demonstrates evidence-based performance optimization through measurable improvements in response time.

The combination of automated testing, manual integration testing, and performance benchmarking supports application reliability and maintainability.

## Navigation

[Back to Home](Home)