# High Level Design (HLD)

# Amrad Greens Farm Management Platform

## Overview

Amrad Greens Farm Management Platform is a full-stack web application designed to manage farm operations and showcase the farm's development journey.

The application consists of two major components:

1. Public Website
2. Admin Portal

The system follows a client-server architecture using React for the frontend and Spring Boot for the backend.

---

# Architecture Diagram

```text
+---------------------+
|     Web Browser     |
+----------+----------+
           |
           v
+---------------------+
| React Frontend      |
| TypeScript + MUI    |
+----------+----------+
           |
      REST APIs
           |
           v
+---------------------+
| Spring Boot Backend |
+----------+----------+
           |
           v
+---------------------+
| PostgreSQL Database |
+---------------------+
```

---

# System Components

## Frontend

Technology:

* React
* TypeScript
* Material UI

Responsibilities:

* Render UI pages
* Call backend APIs
* Handle authentication
* Display dashboard data
* Display public farm information

---

## Backend

Technology:

* Java 17
* Spring Boot 3
* Spring Security
* JWT Authentication
* Spring Data JPA

Responsibilities:

* Business logic
* Authentication
* Authorization
* Database operations
* File management
* API exposure

---

## Database

Technology:

* PostgreSQL

Responsibilities:

* Store farm data
* Store activities
* Store expenses
* Store tree information
* Store tasks
* Store document metadata
* Store photo metadata

---

# Modules

## Authentication Module

Responsibilities:

* User Login
* JWT Token Generation
* User Validation
* Route Protection

Endpoints:

```http
POST /api/auth/login
```

---

## Activity Module

Responsibilities:

* Create Activity
* Update Activity
* Delete Activity
* View Activities

Examples:

* Land Purchased
* Borewell Installed
* Trees Planted
* Harvest Completed

---

## Expense Module

Responsibilities:

* Record Expenses
* Update Expenses
* Expense Reporting

Examples:

* Labour Cost
* Borewell Cost
* Fencing Cost
* Sapling Cost

---

## Tree Module

Responsibilities:

* Manage Tree Records
* Track Plantation Data
* Monitor Tree Counts

Examples:

* Mango Trees
* Guava Trees
* Lemon Trees

---

## Task Module

Responsibilities:

* Create Tasks
* Track Task Status
* Manage Priorities

Examples:

* Soil Testing
* Purchase Saplings
* Install Drip System

---

## Photo Module

Responsibilities:

* Upload Photos
* Manage Gallery
* Associate Photos With Activities

Examples:

* Plantation Photos
* Farm Progress Photos
* Before/After Images

---

## Document Module

Responsibilities:

* Upload Documents
* Download Documents
* Secure Storage

Examples:

* Sale Deed
* Borewell Bills
* Survey Reports

---

## Public Website Module

Responsibilities:

* Display Farm Information
* Display Timeline
* Display Gallery
* Display Tree Information

Accessible without login.

---

# Authentication Flow

```text
User Login
     |
     v
Backend Validation
     |
     v
JWT Generated
     |
     v
Token Returned
     |
     v
Token Sent In API Requests
```

---

# Authorization Strategy

Version 1:

Single Administrator User

Role:

ROLE_ADMIN

Future Support:

* ROLE_MANAGER
* ROLE_WORKER

---

# Request Flow

```text
React UI
   |
   v
REST API Request
   |
   v
Controller
   |
   v
Service Layer
   |
   v
Repository Layer
   |
   v
PostgreSQL
```

---

# Layered Architecture

## Controller Layer

Responsibilities:

* Receive requests
* Validate inputs
* Return responses

---

## Service Layer

Responsibilities:

* Business logic
* Data processing
* Validations

---

## Repository Layer

Responsibilities:

* Database interactions
* CRUD operations

---

# Security Design

Security Features:

* JWT Authentication
* Password Encryption (BCrypt)
* Protected Admin APIs
* Role-Based Access Control

Public APIs:

```http
/api/public/**
```

Protected APIs:

```http
/api/admin/**
```

---

# Deployment Architecture

Development Environment:

```text
React Development Server
        |
Spring Boot Application
        |
PostgreSQL
```

Production Environment:

```text
Browser
   |
React Build
   |
Spring Boot JAR
   |
PostgreSQL
```

---

# Scalability Considerations

Future enhancements:

* Multi-user support
* Mobile application
* IoT integration
* CCTV integration
* E-commerce module
* Worker management
* Analytics dashboard

---

# Assumptions

* Single administrator in Version 1.
* Farm data volume is small.
* Internet connectivity is available.
* PostgreSQL is sufficient for initial deployment.

---

# Version 1 Deliverables

* Authentication Module
* Activity Management
* Expense Management
* Tree Management
* Task Management
* Photo Management
* Public Timeline
* Public Gallery
* Dashboard
* Deployment
