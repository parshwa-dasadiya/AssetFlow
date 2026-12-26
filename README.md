# AssetFlow — Enterprise Asset Management System

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8+-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT%20%2B%20bcrypt-000000?logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

AssetFlow is a full-stack ERP-style **Asset Management System** built with **React**, **Vite**, **Node.js/Express**, and **MySQL**. It manages the complete lifecycle of organizational assets — registration, allocation, transfers, shared resource bookings, maintenance workflows, audits, reporting, and notifications — protected by **JWT authentication** and **role-based access control (RBAC)**.

---

## Architecture

```mermaid
flowchart LR
    Browser["React + Vite Frontend (:5173)"] -->|"JWT in localStorage"| API["Express REST API (:5001)"]
    API --> MW["Auth & RBAC Middleware"]
    MW --> Ctrl["Controllers (Joi Validation)"]
    Ctrl --> Model["Models (mysql2 Pool)"]
    Model --> DB[("MySQL: assetflow_db (14 Tables)")]
```

---

## Key Features

- **Authentication & RBAC:** JWT login/signup with `bcrypt` hashing and four roles (`Admin`, `Asset Manager`, `Department Head`, `Employee`).
- **Dashboard Overview:** Live KPI cards (available/allocated assets, maintenance queue, active bookings, pending transfers, upcoming/overdue returns), unread alerts, and recent activity logs.
- **Organization Setup (Admin):** Manage hierarchical departments, asset categories, employees, and role promotions.
- **Asset Directory:** Register assets with auto-generated `AF-XXXX` tags, track 7 lifecycle states (`Available`, `Allocated`, `Reserved`, `Under Maintenance`, `Lost`, `Retired`, `Disposed`), and search/filter by category, department, status, or bookability.
- **Allocations & Transfers:** Assign assets with duplicate-custody conflict prevention, overdue tracking, transfer request/approval workflows, and return handling.
- **Shared Resource Bookings:** Reserve bookable rooms, projectors, and vehicles with time-slot overlap prevention.
- **Maintenance Workflows:** Priority-based tickets (`Low`–`Critical`) progressing through `Pending` → `Approved`/`Rejected` → `Technician Assigned` → `In Progress` → `Resolved`.
- **Asset Audits:** Create audit cycles, assign auditors, verify items (`Verified`, `Missing`, `Damaged`), and close completed cycles.
- **Reports & Analytics:** Utilization, maintenance frequency, department summaries, and booking heatmap endpoints.
- **Notifications & Activity Logs:** Alerts and chronological audit trails formatted in **IST (`Asia/Kolkata`)**.

---

## Role-Based Access Control (RBAC)

| Module / Action | Admin | Asset Manager | Department Head | Employee |
|---|:---:|:---:|:---:|:---:|
| Login / Signup / Profile | Yes | Yes | Yes | Yes |
| Dashboard KPI & Reports API | Yes | Yes | Yes | — |
| Organization Setup & Departments | Yes | — | — | — |
| Employee Promotion & Status | Yes | — | — | — |
| View Assets | Yes | Yes | Yes | Yes |
| Create / Update Asset & Status | Yes | Yes | — | — |
| Allocate Asset | Yes | Yes | — | — |
| Return Asset / Request Transfer | Yes | Yes | Yes | Yes |
| Approve Transfer | Yes | Yes | Yes | — |
| Resource Bookings | Yes | Yes | Yes | Yes |
| Raise / View Maintenance | Yes | Yes | Yes | Yes |
| Approve / Reject / Resolve Maintenance | Yes | Yes | Yes | — |
| Asset Audits & Activity Logs | Yes | Yes | Yes | — |
| Notifications | Yes | Yes | Yes | Yes |

---

## Project Structure

```text
AssetFlow/
├── package.json                    # Shared scripts & dependencies
├── package-lock.json               # Locked dependency versions
├── .env.example                    # Environment configuration template
├── .gitignore                      # Excludes node_modules, dist, .env
├── README.md                       # Project documentation
├── backend/
│   ├── app.js                      # Express app, CORS, JSON parser & route mounting
│   ├── server.js                   # DB health check & HTTP server entry point
│   ├── setup_db.js                 # Automated schema & seed initializer
│   ├── config/
│   │   └── db.js                   # MySQL2 connection pool
│   ├── controllers/                # 11 controllers with Joi input validation
│   ├── models/                     # 9 MySQL data-access models
│   ├── routes/                     # 12 REST API route modules
│   ├── middleware/                 # JWT auth, single/multi-role RBAC, error handler
│   ├── utils/
│   │   └── apiResponse.js          # Standardized JSON response helpers
│   └── database/
│       ├── schema.sql              # 14 relational InnoDB tables & indexes
│       ├── seed.sql                # Sample roles, departments, users & assets
│       ├── feature-mapping.md      # Full API, schema & module mapping
│       └── README.md               # Database setup reference
└── frontend/
    ├── index.html                  # HTML root entry
    ├── vite.config.js              # Vite + React SWC config (reads root .env)
    ├── refactor_context.js         # Context utility script
    └── src/
        ├── main.jsx                # React DOM mount
        ├── App.jsx                 # Login vs Dashboard shell switcher
        ├── index.css               # Custom theme tokens, KPI cards & styles
        ├── api/client.js           # Fetch wrapper with Bearer JWT support
        ├── context/
        │   └── MockDataContext.jsx # Global state, API calls & IST time helpers
        ├── app/                    # AppShell, Sidebar, Topbar, PageTransition
        ├── components/             # Shared UI & modals (Allocation, Booking, Maintenance)
        └── pages/                  # Login, Dashboard, OrgSetup, AssetDirectory,
                                    # Allocations, Bookings, Maintenance, Audits,
                                    # Reports, Notifications
```

---

## REST API Overview

Base URL: `http://localhost:5001/api`

| Group | Base Path | Key Endpoints |
|---|---|---|
| **Auth** | `/auth` | `POST /signup`, `POST /login`, `GET /me` |
| **Dashboard** | `/dashboard` | `GET /stats`, `GET /summary` |
| **Departments** | `/departments` | `GET /`, `POST /`, `PUT /:id`, `PATCH /:id/status` |
| **Employees** | `/employees` | `GET /`, `POST /promote`, `PATCH /:id/status` |
| **Assets** | `/assets` | `GET /`, `GET /:id`, `POST /`, `PUT /:id`, `PATCH /:id/status` |
| **Allocations** | `/allocations` | `GET /transfers`, `POST /`, `POST /return`, `POST /transfer-request`, `POST /transfer-approve` |
| **Bookings** | `/bookings` | `GET /`, `POST /`, `PUT /:id`, `PATCH /:id/cancel` |
| **Maintenance** | `/maintenance` | `GET /`, `POST /`, `PATCH /:id/status`, `PATCH /:id/approve`, `PATCH /:id/reject`, `PATCH /:id/resolve` |
| **Audits** | `/audits` | `GET /`, `GET /:id`, `POST /` |
| **Reports** | `/reports` | `GET /summary`, `GET /analytics`, `GET /assets-utilization`, `GET /maintenance-frequency`, `GET /department-summary`, `GET /booking-heatmap` |
| **Notifications** | `/notifications` | `GET /`, `PATCH /:id/read` |
| **Activity Logs** | `/activity-logs` | `GET /`, `POST /` |

Full endpoint details and RBAC rules are documented in [backend/database/feature-mapping.md](backend/database/feature-mapping.md).

---

## Database Schema

`assetflow_db` consists of **14 relational InnoDB tables** defined in [backend/database/schema.sql](backend/database/schema.sql):

- **Core:** `roles`, `departments`, `asset_categories`, `users`, `assets`
- **Operations:** `asset_allocations`, `transfer_requests`, `resource_bookings`, `maintenance_requests`
- **Governance:** `audit_cycles`, `audit_cycle_auditors`, `audit_items`, `notifications`, `activity_logs`

---

## How to Run Locally

### Prerequisites
- **Node.js** 18+ and **npm**
- **MySQL** 8+

### 1. Clone the repository & install dependencies
```bash
git clone https://github.com/parshwa-dasadiya/AssetFlow.git
cd AssetFlow
npm install
```

### 2. Configure environment variables
Copy `.env.example` to `.env` in the **project root**:
```bash
# macOS / Linux
cp .env.example .env

# Windows (PowerShell)
Copy-Item .env.example .env
```

Update `.env` with your MySQL credentials and a secret key:
```env
PORT=5001
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=assetflow_db
JWT_SECRET=replace_with_a_strong_random_secret
VITE_API_URL=http://localhost:5001/api
```

> `PORT=5001` avoids conflicts with macOS Control Center (AirPlay Receiver) on port `5000`.

### 3. Start MySQL & initialize the database
Start your MySQL service (e.g., on macOS: `brew services start mysql`), then run:
```bash
npm run setup:db
```
This runs `backend/setup_db.js` to create `assetflow_db`, apply `schema.sql`, and load demo records from `seed.sql`.

### 4. Start backend and frontend servers
Open **two separate terminals** from the project root:

**Terminal 1 — Backend API (`http://localhost:5001/api`):**
```bash
npm run dev
```
Expected output:
```text
MySQL database connection successful
Server is running on port 5001
```

**Terminal 2 — Frontend UI (`http://localhost:5173/`):**
```bash
npm run frontend:dev
```
Expected output:
```text
Local: http://localhost:5173/
```

Open **http://localhost:5173/** in your browser.

---

## Demo Accounts

Seeded by [backend/database/seed.sql](backend/database/seed.sql) for quick testing:

| Role | Email | Password |
|---|---|---|
| Admin | `admin@assetflow.com` | `hashed_admin_pw` |
| Asset Manager | `manager@assetflow.com` | `hashed_manager_pw` |
| Department Head | `head@assetflow.com` | `hashed_head_pw` |
| Employee | `ravi@assetflow.com` | `hashed_ravi_pw` |
| Employee | `priya@assetflow.com` | `hashed_priya_pw` |
| Employee (Auditor) | `auditor@assetflow.com` | `hashed_auditor_pw` |

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run setup:db` | Create and seed `assetflow_db` via `backend/setup_db.js` |
| `npm run dev` | Start Express backend with `nodemon` (auto-reload) |
| `npm start` | Start Express backend with `node` |
| `npm run frontend:dev` | Start Vite React development server |
| `npm run frontend:build` | Build production bundle into `frontend/dist/` |

---

## Troubleshooting

- **`EADDRINUSE: address already in use`:** Another process is already using `PORT`. Stop the previous server or change both `PORT` and `VITE_API_URL` in `.env`.
- **MySQL connection failed:** Verify MySQL is running (`brew services list` on macOS) and that `DB_HOST`, `DB_PORT`, `DB_USER`, and `DB_PASSWORD` in `.env` match your local server.

---

## Documentation

- [backend/database/feature-mapping.md](backend/database/feature-mapping.md) — Complete module mapping, API details, RBAC matrix & storage behavior
- [backend/database/README.md](backend/database/README.md) — Database files & setup guide
