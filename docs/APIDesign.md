# API Design

# Amrad Greens Farm Management Platform

## Overview

This document defines the REST APIs for Version 1 of the Amrad Greens Farm Management Platform.

Base URL:

/api

API Categories:

* Authentication APIs
* Admin APIs
* Public APIs

---

# Authentication APIs

## Login

Endpoint

POST /api/auth/login

Authentication Required

No

Request

```json
{
  "username": "admin",
  "password": "password"
}
```

Response

```json
{
  "accessToken": "jwt-token",
  "tokenType": "Bearer"
}
```

---

# Activity APIs

## Activity Types

Supported values:

* LAND_PURCHASE
* LAND_DEVELOPMENT
* BOREWELL
* FENCING
* ELECTRICITY
* IRRIGATION
* PLANTATION
* HARVEST
* MAINTENANCE
* OTHER

---

## Create Activity

POST /api/admin/activities

Request

```json
{
  "title": "Borewell Installed",
  "description": "Borewell completed successfully",
  "activityType": "BOREWELL",
  "activityDate": "2026-06-15",
  "public": true
}
```

Response

```json
{
  "id": 1,
  "message": "Activity created successfully"
}
```

---

## Get All Activities

GET /api/admin/activities

---

## Get Activity By Id

GET /api/admin/activities/{id}

---

## Update Activity

PUT /api/admin/activities/{id}

---

## Delete Activity

DELETE /api/admin/activities/{id}

---

# Tree APIs

## Create Tree Plantation Record

POST /api/admin/trees

Request

```json
{
  "treeName": "Mango",
  "variety": "Banganapalli",
  "quantity": 50,
  "plantingDate": "2026-06-15",
  "status": "PLANTED",
  "notes": "First plantation batch"
}
```

Response

```json
{
  "id": 1,
  "message": "Tree plantation record created successfully"
}
```

---

## Plantation Activity Generation

When a tree plantation record is created, the system may automatically create a timeline activity.

Example Generated Activity:

```text
50 Mango Trees Planted
```

This activity will appear on the public timeline if marked as public.

---

## Get All Trees

GET /api/admin/trees

---

## Get Tree By Id

GET /api/admin/trees/{id}

---

## Update Tree

PUT /api/admin/trees/{id}

---

## Delete Tree

DELETE /api/admin/trees/{id}

---

# Expense APIs

## Create Expense

POST /api/admin/expenses

Request

```json
{
  "category": "FENCING",
  "amount": 120000,
  "vendor": "ABC Traders",
  "expenseDate": "2026-06-01",
  "notes": "Compound wall material"
}
```

Response

```json
{
  "id": 1,
  "message": "Expense created successfully"
}
```

---

## Get All Expenses

GET /api/admin/expenses

---

## Get Expense By Id

GET /api/admin/expenses/{id}

---

## Update Expense

PUT /api/admin/expenses/{id}

---

## Delete Expense

DELETE /api/admin/expenses/{id}

---

## Expense Summary

GET /api/admin/expenses/summary

Response

```json
{
  "totalExpense": 250000,
  "thisMonthExpense": 15000
}
```

---

# Task APIs

## Create Task

POST /api/admin/tasks

Request

```json
{
  "title": "Install Drip Irrigation",
  "description": "Complete installation before plantation",
  "dueDate": "2026-07-01",
  "priority": "HIGH",
  "status": "PENDING"
}
```

---

## Get All Tasks

GET /api/admin/tasks

---

## Get Task By Id

GET /api/admin/tasks/{id}

---

## Update Task

PUT /api/admin/tasks/{id}

---

## Delete Task

DELETE /api/admin/tasks/{id}

---

# Photo APIs

## Upload Photo

POST /api/admin/photos

Content Type

multipart/form-data

Fields

* file
* caption
* activityId
* isPublic

Response

```json
{
  "id": 1,
  "message": "Photo uploaded successfully"
}
```

---

## Get All Photos

GET /api/admin/photos

---

## Delete Photo

DELETE /api/admin/photos/{id}

---

# Document APIs

## Upload Document

POST /api/admin/documents

Content Type

multipart/form-data

Fields

* file
* documentType

Examples:

* SALE_DEED
* SURVEY_REPORT
* ELECTRICITY_DOCUMENT
* BOREWELL_INVOICE

---

## Get All Documents

GET /api/admin/documents

---

## Delete Document

DELETE /api/admin/documents/{id}

---

# Dashboard APIs

## Dashboard Summary

GET /api/admin/dashboard

Response

```json
{
  "totalActivities": 50,
  "totalTrees": 500,
  "totalExpenses": 250000,
  "pendingTasks": 8,
  "recentActivities": [],
  "upcomingTasks": []
}
```

---

# Public APIs

Public APIs do not require authentication.

---

## Public Timeline

GET /api/public/timeline

Response

```json
[
  {
    "title": "Land Purchased",
    "activityDate": "2025-11-10"
  },
  {
    "title": "50 Mango Trees Planted",
    "activityDate": "2026-06-15"
  }
]
```

---

## Public Activities

GET /api/public/activities

Returns only activities marked as public.

---

## Public Gallery

GET /api/public/gallery

Returns only photos marked as public.

---

## Public Trees

GET /api/public/trees

Response

```json
[
  {
    "treeName": "Mango",
    "variety": "Banganapalli",
    "quantity": 50
  }
]
```

---

## Public Farm Statistics

GET /api/public/stats

Response

```json
{
  "farmArea": "1 Acre",
  "totalTrees": 500,
  "totalActivities": 25
}
```

---

# Error Response Format

All APIs should return a common error response.

Example

```json
{
  "timestamp": "2026-06-03T10:30:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed"
}
```

---

# HTTP Status Codes

| Status Code | Meaning               |
| ----------- | --------------------- |
| 200         | Success               |
| 201         | Created               |
| 400         | Bad Request           |
| 401         | Unauthorized          |
| 403         | Forbidden             |
| 404         | Not Found             |
| 500         | Internal Server Error |

---

# Version 1 API Summary

Authentication

* Login

Admin Modules

* Activities
* Trees
* Expenses
* Tasks
* Photos
* Documents
* Dashboard

Public Modules

* Timeline
* Activities
* Gallery
* Trees
* Farm Statistics

Version 1 follows REST principles and provides all APIs required for the Amrad Greens Farm Management Platform.
