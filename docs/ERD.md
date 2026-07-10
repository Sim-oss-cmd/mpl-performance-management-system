# Entity Relationship Document (ERD)

## Performance Management System

---

# 1. Overview

The Performance Management System database stores employee performance information, agreements, KPIs, reviews, evaluations, notifications, and audit logs.

---

# 2. Entities

## User

| Field    | Type    |
| -------- | ------- |
| user_id  | PK      |
| username | varchar |
| password | varchar |
| email    | varchar |
| role     | varchar |

---

## Department

| Field           | Type    |
| --------------- | ------- |
| department_id   | PK      |
| department_name | varchar |
| description     | text    |

---

## Employee

| Field         | Type    |
| ------------- | ------- |
| employee_id   | PK      |
| user_id       | FK      |
| department_id | FK      |
| first_name    | varchar |
| last_name     | varchar |
| position      | varchar |
| email         | varchar |

---

## PerformanceAgreement

| Field           | Type    |
| --------------- | ------- |
| agreement_id    | PK      |
| employee_id     | FK      |
| year            | integer |
| status          | varchar |
| submission_date | date    |

---

## KPI

| Field        | Type    |
| ------------ | ------- |
| kpi_id       | PK      |
| agreement_id | FK      |
| title        | varchar |
| description  | text    |
| weight       | decimal |
| target       | varchar |

---

## Review

| Field     | Type    |
| --------- | ------- |
| review_id | PK      |
| kpi_id    | FK      |
| quarter   | integer |
| score     | decimal |
| comments  | text    |

---

## Evaluation

| Field          | Type    |
| -------------- | ------- |
| evaluation_id  | PK      |
| review_id      | FK      |
| supervisor_id  | FK      |
| rating         | decimal |
| recommendation | text    |

---

## Notification

| Field           | Type    |
| --------------- | ------- |
| notification_id | PK      |
| user_id         | FK      |
| title           | varchar |
| message         | text    |
| status          | varchar |

---

## AuditLog

| Field       | Type     |
| ----------- | -------- |
| audit_id    | PK       |
| user_id     | FK       |
| action      | varchar  |
| action_date | datetime |

---

# 3. Relationships

Department (1) ---- (M) Employee

User (1) ---- (1) Employee

Employee (1) ---- (M) PerformanceAgreement

PerformanceAgreement (1) ---- (M) KPI

KPI (1) ---- (M) Review

Review (1) ---- (1) Evaluation

User (1) ---- (M) Notification

User (1) ---- (M) AuditLog

---

# 4. Future Database Enhancements

* Evidence Uploads
* Performance Appeals
* Competency Assessments
* Workflow Approvals
* Dashboard Analytics Tables
