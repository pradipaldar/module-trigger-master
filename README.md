# Module Trigger Master

A full-stack **Maker-Checker Module Trigger Management System** built using
**Spring Boot, React, MySQL and JWT Authentication**.

The application allows users to manage modules, request changes, approve or
reject requests, monitor module status, and maintain audit and login history.

---

## 🚀 Project Overview

Module Trigger Master is a web-based application designed to manage and
control module/service execution.

The system follows a **Maker-Checker workflow**:

- Maker creates or requests changes to modules.
- Checker reviews pending requests.
- Checker can approve or reject requests.
- Approved changes are applied to the module.
- All important activities are recorded in audit logs.

---

## 🏗️ Architecture

The application consists of two main parts:

```text
Module Trigger Master
│
├── Backend
│   └── Spring Boot REST API
│
└── Frontend
    └── React + Vite