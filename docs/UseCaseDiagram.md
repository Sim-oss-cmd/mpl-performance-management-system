# Use Case Diagram Document

## Performance Management System (PMS)

### Mpumalanga Provincial Legislature

---

# 1. Introduction

This document identifies the actors and use cases involved in the Performance Management System (PMS).

The purpose of the Use Case Diagram is to show how users interact with the system and define the system's functional scope.

---

# 2. System Actors

## Employee

The Employee is responsible for managing personal performance information and participating in the performance management process.

### Employee Use Cases

* Login
* View Dashboard
* Create Performance Agreement
* Edit Performance Agreement
* Submit Performance Agreement
* Create KPI
* Update KPI
* View KPIs
* Submit Quarterly Review
* View Performance Results
* View Notifications
* Update Profile
* Logout

---

## Supervisor

The Supervisor is responsible for reviewing and evaluating employee performance.

### Supervisor Use Cases

* Login
* View Dashboard
* Review Performance Agreement
* Approve Agreement
* Reject Agreement
* Review KPIs
* Evaluate Employee Performance
* Submit Evaluation
* View Reports
* View Notifications
* Logout

---

## Human Resources Officer

The HR Officer oversees organizational performance management activities.

### HR Officer Use Cases

* Login
* View Dashboard
* Manage Departments
* Monitor Performance Cycles
* Generate Reports
* View Performance Statistics
* Manage Performance Periods
* View Audit Logs
* Logout

---

## System Administrator

The System Administrator manages the technical operation of the system.

### Administrator Use Cases

* Login
* Create Users
* Update Users
* Delete Users
* Assign Roles
* Manage Permissions
* Manage System Settings
* View Audit Logs
* Manage Notifications
* Logout

---

# 3. Use Case Relationships

## Employee

Employee → Create Performance Agreement

Employee → Manage KPIs

Employee → Submit Reviews

Employee → View Results

---

## Supervisor

Supervisor → Review Agreements

Supervisor → Approve Agreements

Supervisor → Evaluate Performance

Supervisor → Generate Recommendations

---

## HR Officer

HR Officer → Generate Reports

HR Officer → Monitor Performance

HR Officer → Manage Departments

---

## Administrator

Administrator → Manage Users

Administrator → Manage Roles

Administrator → Configure System

Administrator → View Audit Logs

---

# 4. Text-Based Use Case Diagram

Employee

├── Login

├── Create Performance Agreement

├── Manage KPIs

├── Submit Reviews

├── View Results

└── Logout

Supervisor

├── Login

├── Review Agreements

├── Approve Agreements

├── Evaluate Employees

└── Logout

HR Officer

├── Login

├── Manage Departments

├── Generate Reports

├── Monitor Performance Cycles

└── Logout

Administrator

├── Login

├── Manage Users

├── Assign Roles

├── Configure System

└── Logout

---

# 5. Future Use Cases

The following features may be added in future releases:

* Email Notifications
* SMS Notifications
* Mobile Application Access
* Performance Appeals
* Digital Signatures
* Single Sign-On (SSO)

---

# 6. Conclusion

The Use Case Diagram identifies all primary interactions between users and the Performance Management System. These use cases will guide database design, interface design, and software development activities.
