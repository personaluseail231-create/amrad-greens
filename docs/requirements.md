# Amrad Greens Farm Management Platform

## Project Overview

Amrad Greens Farm Management Platform is a full-stack web application designed to document, manage, and showcase the development journey of Amrad 

Greens Farm.

The platform serves two purposes:

1. Public Farm Website
2. Private Admin Portal

The system allows visitors to view the farm's progress and journey while providing administrators with tools to manage activities, expenses, trees, tasks, photos, and documents.

---

# Objectives

## Business Objectives

* Digitally document the farm journey.
* Maintain farm records in a centralized system.
* Showcase farm development to visitors.
* Track expenses and activities performed on the farm.
* Build a long-term farm management platform.

## Technical Objectives

* Build a real-world full-stack application.
* Demonstrate Java and Spring Boot expertise.
* Demonstrate React and TypeScript skills.
* Deploy a production-ready application.
* Use modern cloud hosting solutions.

---

# Scope

## In Scope (Version 1)

### Public Website

* Home Page
* About Farm
* Farm Journey Timeline
* Farm Updates
* Trees Information
* Gallery
* Contact Page

### Admin Portal

* User Authentication
* Dashboard
* Activity Management
* Expense Tracking
* Tree Management
* Task Management
* Photo Management
* Document Management

---

## Out of Scope (Version 1)

The following features are planned for future releases and will not be developed in Version 1:

* E-Commerce
* Worker Portal
* Mobile Application
* IoT Device Integration
* CCTV Integration
* Weather Monitoring
* Yield Analytics
* Subscription Services
* Customer Orders

---

# User Roles

## Public User

A visitor who can view public information about the farm.

### Permissions

* View farm information
* View timeline
* View public activities
* View gallery
* View tree information

### Restrictions

* Cannot login
* Cannot modify data
* Cannot view expenses
* Cannot view documents

---

## Administrator

Farm owner or authorized administrator.

### Permissions

* Login to admin portal
* Create activities
* Manage expenses
* Manage trees
* Manage tasks
* Upload photos
* Upload documents
* Manage public content

---

# Functional Requirements

## Authentication Module

### Features

* Login
* Logout
* JWT Authentication
* Protected Admin Routes

---

## Activity Module

### Features

* Create Activity
* Update Activity
* Delete Activity
* View Activities

### Activity Fields

* Title
* Description
* Activity Type
* Activity Date
* Public Visibility Flag

---

## Expense Module

### Features

* Add Expense
* Edit Expense
* Delete Expense
* View Expenses

### Expense Fields

* Category
* Amount
* Expense Date
* Vendor
* Notes

---

## Tree Module

### Features

* Add Tree Record
* Edit Tree Record
* Delete Tree Record
* View Tree Records

### Tree Fields

* Tree Name
* Variety
* Quantity
* Planting Date
* Status

---

## Task Module

### Features

* Create Task
* Update Task
* Delete Task
* Track Task Status

### Task Fields

* Title
* Description
* Due Date
* Priority
* Status

---

## Photo Module

### Features

* Upload Photos
* Associate Photos With Activities
* Public/Private Visibility

### Photo Fields

* File Name
* Caption
* Upload Date
* Visibility Status

---

## Document Module

### Features

* Upload Documents
* Download Documents
* Delete Documents

### Example Documents

* Sale Deed
* Survey Reports
* Borewell Bills
* Electricity Documents

---

# Dashboard Requirements

The admin dashboard shall display:

* Total Activities
* Total Trees
* Total Expenses
* Pending Tasks
* Recent Activities
* Upcoming Tasks

---

# Non-Functional Requirements

## Security

* Password Encryption
* JWT Authentication
* Protected APIs
* Role-Based Authorization

## Performance

* API Response Time < 2 Seconds
* Support Image Uploads
* Pagination for Large Data Sets

## Availability

* Accessible through Web Browser
* Hosted on Cloud Infrastructure

## Maintainability

* Modular Architecture
* Layered Design
* Clean Code Practices

---

# Technology Stack

## Backend

* Java 17
* Spring Boot 3
* Spring Security
* Spring Data JPA
* PostgreSQL

## Frontend

* React
* TypeScript
* Material UI

## Hosting

* Frontend: Vercel
* Backend: Render
* Database: Neon PostgreSQL

---

# Success Criteria

Version 1 will be considered successful when:

* Public website is accessible online.
* Administrator can login securely.
* Activities can be managed.
* Expenses can be tracked.
* Trees can be managed.
* Photos can be uploaded.
* Timeline is visible publicly.
* Application is deployed and usable in production.
