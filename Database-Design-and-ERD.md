# Database Design and ERD

## 1. Database Overview

Qaryati uses PostgreSQL as its relational database management system. The database is designed to store structured information about Palestinian villages while maintaining data integrity, consistency, and traceability.

Prisma ORM is used for structured database operations, while parameterized native SQL is used for performance-critical queries.

## 2. Database Schema

The database consists of 12 models.

| Entity | Description |
|---|---|
| User | Stores user accounts, credentials, and roles |
| Village | Stores geographical and historical village information |
| VillageName | Stores historical and alternative village names |
| Source | Stores information sources and references |
| PopulationRecord | Stores population statistics by year |
| HistoricalEvent | Stores historical events |
| Landmark | Stores geographical and cultural landmarks |
| Agriculture | Stores agricultural products and information |
| Facility | Stores public and community facilities |
| AuditLog | Tracks data modifications and responsible users |
| VillageRelationship | Represents relationships between villages |
| CulturalHeritage | Stores traditions, customs, food, crafts, and cultural information |

## 3. Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    User ||--o{ AuditLog : writes
    Village ||--o{ VillageName : has
    Village ||--o{ PopulationRecord : has
    Village ||--o{ HistoricalEvent : has
    Village ||--o{ Landmark : has
    Village ||--o{ Agriculture : has
    Village ||--o{ Facility : has
    Village ||--o{ CulturalHeritage : has
    Village o|--o{ AuditLog : contextualizes
    Source o|--o{ VillageName : cites
    Source o|--o{ PopulationRecord : cites
    Source o|--o{ HistoricalEvent : cites
    Source o|--o{ Landmark : cites
    Source o|--o{ CulturalHeritage : cites
    Village ||--o{ VillageRelationship : fromVillage
    Village ||--o{ VillageRelationship : toVillage
```

## 4. Database Fields

| Entity | Main Fields |
|---|---|
| User | id, email, name, passwordHash, role, createdAt, updatedAt |
| Village | id, nameArabic, nameEnglish, nameOrigin, governorate, municipality, latitude, longitude, locationDetails, areaKm2, elevationMeters, historicalOverview, verificationStatus |
| VillageName | id, villageId, name, type, language, sourceId |
| Source | id, title, url, author, publisher, publishedYear |
| PopulationRecord | id, villageId, year, population, sourceId, notes |
| HistoricalEvent | id, villageId, title, description, eventYear, sourceId |
| Landmark | id, villageId, name, type, description, latitude, longitude, sourceId |
| Agriculture | id, villageId, productName, category, description |
| Facility | id, villageId, name, type, description |
| AuditLog | id, userId, villageId, action, entityType, entityId, oldValue, newValue, createdAt |
| VillageRelationship | id, fromVillageId, toVillageId, type, description |
| CulturalHeritage | id, villageId, name, category, description, sourceId |

## 5. Database Relationships

- One village can have multiple population records.
- One village can have multiple historical events.
- One village can have multiple alternative names.
- One village can have multiple landmarks.
- One village can have multiple agricultural records.
- One village can have multiple facilities.
- One village can have multiple cultural heritage records.
- One user can generate multiple audit logs.
- One source can be referenced by multiple supported records.
- Villages can be connected through the VillageRelationship entity.

## 6. Database Integrity

The database implements:

- Primary keys.
- Foreign keys.
- Unique constraints.
- Required and optional fields.
- Cascade deletion for dependent village records.
- SetNull deletion behavior for village references in audit logs.
- Database transactions.

User email addresses are unique.

Village relationships use a composite unique constraint to prevent duplicate relationships of the same type.

## 7. Database Indexing

Indexes are implemented to improve frequently executed queries.

| Entity | Indexed Fields |
|---|---|
| Village | governorate |
| Village | nameArabic |
| PopulationRecord | villageId, year |
| AuditLog | userId, createdAt |
| AuditLog | entityType, entityId |
| VillageRelationship | toVillageId |
| CulturalHeritage | villageId, category |
| CulturalHeritage | sourceId |

## 8. Database Transactions and Audit Logging

Database transactions ensure consistency between related operations.

For example, village creation and its corresponding audit log can be executed within the same transaction.

Audit logs record:

- Responsible user.
- Operation type.
- Entity type and identifier.
- Previous values.
- Updated values.
- Timestamp.

## 9. Data Verification

Village records support the following verification statuses:

- DRAFT
- VERIFIED
- REJECTED

Authorized administrators can verify or reject village records.

Supported modification operations reopen previously verified villages to DRAFT for further review.

## 10. Database Performance Optimization

The optimized village listing implementation performs searching, filtering, sorting, and pagination directly in PostgreSQL.

Parameterized SQL queries use:

- WHERE
- ORDER BY
- LIMIT
- OFFSET

This approach reduces unnecessary data retrieval and application-level processing.

## 11. Database Selection Justification

PostgreSQL was selected because it provides:

- Reliable relational data management.
- Foreign key constraints.
- Transaction support.
- Indexing capabilities.
- JSONB support for audit records.
- Efficient query processing.
- Compatibility with Prisma ORM.

## 12. Database Documentation

The following files provide the detailed schema, field types, nullability, relationships, and migration history.

- [Prisma Schema](https://github.com/Batool222/Qaryati/blob/main/prisma/schema.prisma)
- [Detailed ERD](https://github.com/Batool222/Qaryati/blob/main/docs/erd.md)
- [Database Migrations](https://github.com/Batool222/Qaryati/tree/main/migrations)

## Navigation

[Back to Home](Home)