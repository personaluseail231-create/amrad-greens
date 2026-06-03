# Database Design

# Amrad Greens Farm Management Platform

## Overview

This document defines the database schema for Version 1 of the Amrad Greens Farm Management Platform.

Database Technology:

* PostgreSQL

Database Naming Convention:

* Snake Case
* Singular Table Names
* Primary Key: id
* Foreign Keys: <table_name>_id

---

# Entity Relationship Overview

```text
User
 |
 ├── Activity
 |      |
 |      └── Photo
 |
 ├── Expense
 |
 ├── Tree
 |
 ├── Task
 |
 └── Document
```

---

# User Table

Table Name:

```sql
user
```

Purpose:

Stores administrator login information.

Columns:

| Column Name | Data Type    | Constraints      |
| ----------- | ------------ | ---------------- |
| id          | BIGSERIAL    | PK               |
| username    | VARCHAR(100) | UNIQUE, NOT NULL |
| email       | VARCHAR(255) | UNIQUE, NOT NULL |
| password    | VARCHAR(255) | NOT NULL         |
| role        | VARCHAR(50)  | NOT NULL         |
| created_at  | TIMESTAMP    | NOT NULL         |
| updated_at  | TIMESTAMP    | NOT NULL         |

---

# Activity Table

Table Name:

```sql
activity
```

Purpose:

Stores farm activities and milestones.

Examples:

* Land Purchased
* Borewell Installed
* Trees Planted
* Harvest Completed

Columns:

| Column Name   | Data Type    | Constraints  |
| ------------- | ------------ | ------------ |
| id            | BIGSERIAL    | PK           |
| title         | VARCHAR(255) | NOT NULL     |
| description   | TEXT         |              |
| activity_type | VARCHAR(100) | NOT NULL     |
| activity_date | DATE         | NOT NULL     |
| is_public     | BOOLEAN      | DEFAULT TRUE |
| created_at    | TIMESTAMP    | NOT NULL     |
| updated_at    | TIMESTAMP    | NOT NULL     |

---

# Expense Table

Table Name:

```sql
expense
```

Purpose:

Stores farm expenditure records.

Columns:

| Column Name  | Data Type     | Constraints |
| ------------ | ------------- | ----------- |
| id           | BIGSERIAL     | PK          |
| category     | VARCHAR(100)  | NOT NULL    |
| amount       | DECIMAL(12,2) | NOT NULL    |
| vendor       | VARCHAR(255)  |             |
| expense_date | DATE          | NOT NULL    |
| notes        | TEXT          |             |
| created_at   | TIMESTAMP     | NOT NULL    |
| updated_at   | TIMESTAMP     | NOT NULL    |

---

## Tree Table

Purpose:

Stores plantation information for each tree type planted on the farm.

Examples:

* Mango - 50
* Guava - 20
* Lemon - 15

Columns:

| Column Name   | Data Type    | Constraints |
| ------------- | ------------ | ----------- |
| id            | BIGSERIAL    | PK          |
| tree_name     | VARCHAR(100) | NOT NULL    |
| variety       | VARCHAR(100) |             |
| quantity      | INTEGER      | NOT NULL    |
| planting_date | DATE         |             |
| status        | VARCHAR(50)  |             |
| notes         | TEXT         |             |
| created_at    | TIMESTAMP    | NOT NULL    |
| updated_at    | TIMESTAMP    | NOT NULL    |

Example Record:

tree_name = Mango

variety = Banganapalli

quantity = 50

planting_date = 2026-06-15

status = PLANTED

---

# Task Table

Table Name:

```sql
task
```

Purpose:

Stores upcoming and completed farm tasks.

Columns:

| Column Name | Data Type    | Constraints |
| ----------- | ------------ | ----------- |
| id          | BIGSERIAL    | PK          |
| title       | VARCHAR(255) | NOT NULL    |
| description | TEXT         |             |
| due_date    | DATE         |             |
| priority    | VARCHAR(50)  |             |
| status      | VARCHAR(50)  |             |
| created_at  | TIMESTAMP    | NOT NULL    |
| updated_at  | TIMESTAMP    | NOT NULL    |

Example Priority Values:

* LOW
* MEDIUM
* HIGH

Example Status Values:

* PENDING
* IN_PROGRESS
* COMPLETED

---

# Photo Table

Table Name:

```sql
photo
```

Purpose:

Stores uploaded image metadata.

Columns:

| Column Name | Data Type    | Constraints  |
| ----------- | ------------ | ------------ |
| id          | BIGSERIAL    | PK           |
| activity_id | BIGINT       | FK           |
| file_name   | VARCHAR(255) | NOT NULL     |
| file_path   | VARCHAR(500) | NOT NULL     |
| caption     | VARCHAR(500) |              |
| is_public   | BOOLEAN      | DEFAULT TRUE |
| uploaded_at | TIMESTAMP    | NOT NULL     |

Relationship:

```text
Activity (1) ---- (Many) Photo
```

---

# Document Table

Table Name:

```sql
document
```

Purpose:

Stores uploaded document metadata.

Columns:

| Column Name   | Data Type    | Constraints |
| ------------- | ------------ | ----------- |
| id            | BIGSERIAL    | PK          |
| document_name | VARCHAR(255) | NOT NULL    |
| file_path     | VARCHAR(500) | NOT NULL    |
| document_type | VARCHAR(100) |             |
| uploaded_at   | TIMESTAMP    | NOT NULL    |

Examples:

* Sale Deed
* Survey Report
* Electricity Bill
* Borewell Invoice

---

# Relationships

## Activity → Photo

Relationship:

```text
One Activity
      |
      |
Many Photos
```

Foreign Key:

```sql
photo.activity_id
```

---

# Audit Fields

All business tables should contain:

```sql
created_at
updated_at
```

Purpose:

* Record creation timestamp
* Record modification timestamp

---

# Indexing Strategy

Indexes should be created on:

Activity Table

```sql
activity_date
activity_type
is_public
```

Expense Table

```sql
expense_date
category
```

Task Table

```sql
status
due_date
```

Tree Table

```sql
tree_name
```

---

# Future Tables (Not in Version 1)

The following tables may be added later:

* crop
* harvest
* irrigation
* worker
* weather_log
* sensor_data
* cctv_camera
* customer
* order

---

# Version 1 Database Summary

Tables:

1. user
2. activity
3. expense
4. tree
5. task
6. photo
7. document

Total Tables: 7

This schema provides all required functionality for Version 1 while remaining simple, maintainable, and scalable.
