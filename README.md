# Role-Based Task & SLA Routing API

A secure backend REST API service built with **Python (FastAPI)**, **JWT Authentication**, and **MySQL** to automate support ticket routing, enforce Role-Based Access Control (RBAC), and monitor SLA breach deadlines.

## Key Features
- **JWT & Role-Based Access Control (RBAC):** Restricts endpoints and data visibility by user role (`Agent`, `Team Lead`, `Admin`).
- **Automated SLA Routing:** Assigns incoming requests based on priority and calculates SLA resolution deadlines automatically.
- **Optimized SQL Reporting:** Uses normalized relational tables and indexed queries for fast SLA compliance tracking.

## Tech Stack
- **Backend:** Python 3.11, FastAPI, Pydantic
- **Security:** JWT (`Bearer` Token Authentication), RBAC Middleware
- **Database:** MySQL / SQL
