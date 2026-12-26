# AssetFlow — Project Overview & Complete Feature Mapping

## 1. Project Overview

**AssetFlow** is a full-stack ERP-style Asset Management System designed to help organizations register, allocate, transfer, book, maintain, audit, and report on physical and shared assets (laptops, furniture, vehicles, meeting rooms, etc.).

### Tech Stack
- **Frontend:** React 18, Vite 5 (`@vitejs/plugin-react-swc`), Tailwind CSS (CDN), custom CSS (`src/index.css`)
- **Backend:** Node.js, Express 4, CORS, dotenv, Joi validation
- **Authentication:** JWT (`jsonwebtoken`) + `bcrypt` password hashing (with plaintext fallback for seeded demo rows in `controllers/authController.js`)
- **Database:** MySQL (`mysql2/promise` connection pool) — 14 relational InnoDB tables
- **Dev Tooling:** `nodemon` (backend auto-reload), Vite HMR (frontend)

---

## 2. Architecture Overview

```mermaid
flowchart LR
    Browser["Browser (React + Vite :5173)"] -->|"localStorage: assetflow_token"| Client["API Client (src/api/client.js)"]
    Client -->|"REST JSON + Bearer JWT"| Express["Express API (:5001)"]
    Express --> Middleware["requireAuth / requireRole / errorHandler"]
    Middleware --> Controllers["Controllers (Joi validation)"]
    Controllers --> Models["Models (mysql2 pool)"]
    Models --> MySQL[("MySQL: assetflow_db (14 tables)")]
```

- **State & Data Context:** `src/context/MockDataContext.jsx` manages all UI state, loads initial data via `GET` API calls, handles actions, and formats timestamps in **Indian Standard Time (IST / `Asia/Kolkata`)**.
- **Environment Config:** `.env` configures `PORT=5001` (avoiding macOS Control Center on port `5000`), MySQL credentials, `JWT_SECRET`, and `VITE_API_URL=http://localhost:5001/api`.

---

## 3. Folder Structure

```text
AssetFlow-main/
├── package.json               # Scripts & dependencies
├── .env.example               # Environment variable template
├── README.md                  # Quick start & project overview
├── backend/
│   ├── app.js                 # Express app setup, CORS, JSON parser, route mounting
│   ├── server.js              # Entry point: checks DB connection, starts HTTP server
│   ├── setup_db.js            # Initializes assetflow_db with schema.sql + seed.sql
│   ├── config/
│   │   └── db.js              # MySQL2 connection pool
│   ├── database/
│   │   ├── schema.sql         # 14 InnoDB tables, foreign keys, enums, indexes
│   │   ├── seed.sql           # Seeded roles, departments, categories, users, assets, etc.
│   │   ├── feature-mapping.md # This document
│   │   └── README.md          # Empty placeholder
│   ├── middleware/
│   │   ├── requireAuth.js     # Verifies Bearer JWT token using process.env.JWT_SECRET
│   │   ├── requireRole.js     # Single-role authorization guard
│   │   ├── requireRoles.js    # Multi-role authorization guard
│   │   └── errorHandler.js    # Global Express error handler
│   ├── utils/
│   │   └── apiResponse.js     # Standardized successResponse / errorResponse helpers
│   ├── routes/                # 12 Express route files
│   ├── controllers/           # 11 controller files (notificationRoutes queries DB inline)
│   └── models/                # 9 data-access model files
└── frontend/
    ├── index.html             # HTML root (loads Tailwind CSS CDN + /src/main.jsx)
    ├── vite.config.js         # Vite + React SWC config (envDir: '..')
    └── src/
        ├── main.jsx           # React DOM entry point
        ├── App.jsx            # Root router switching Login vs Dashboard
        ├── index.css          # Design tokens, KPI cards, layout styles
        ├── api/client.js      # Fetch wrapper + Bearer token + localStorage helpers
        ├── context/
        │   └── MockDataContext.jsx # Global state, IST time helpers, API integration
        ├── app/               # AppShell, Sidebar, Topbar, PageTransition
        ├── components/        # Shared components + modals/
        │   └── modals/        # BaseModal, AllocationModal, BookingModal, MaintenanceModal
        └── pages/             # Login, Dashboard, OrgSetup, AssetDirectory, AllocationsPage,
                               # BookingsPage, MaintenancePage, AuditPage, ReportsPage,
                               # NotificationsPage
```

---

## 4. User Roles & Access Control (RBAC)

Roles seeded in `roles`: **`Admin`**, **`Asset Manager`**, **`Department Head`**, **`Employee`**.

| Capability / Module | Admin | Asset Manager | Department Head | Employee |
|---|:---:|:---:|:---:|:---:|
| Login / Signup / Profile (`/me`) | Yes | Yes | Yes | Yes |
| Dashboard KPI & Summary API | Yes | Yes | Yes | No (UI shows fallback) |
| Organization Setup (Departments API & UI) | Yes | No | No | No |
| View Assets | Yes | Yes | Yes | Yes |
| Create / Update Asset & Status | Yes | Yes | No | No |
| Allocate Asset | Yes | Yes | No (UI also allows check) | No |
| Return Asset / Request Transfer | Yes | Yes | Yes | Yes |
| Approve Transfer | Yes | Yes | Yes | No |
| Resource Bookings (List / Create / Update / Cancel) | Yes | Yes | Yes | Yes |
| Raise & View Maintenance Requests | Yes | Yes | Yes | Yes |
| Approve / Reject / Resolve Maintenance | Yes | Yes | Yes | No |
| Asset Audits (UI + API) | Yes | Yes | Yes | No |
| Reports & Analytics (UI + API) | Yes | Yes | Yes | No |
| Notifications (List / Mark Read) | Yes | Yes | Yes | Yes |
| Activity Logs (Read) | Yes | Yes | Yes | No |
| Promote Employee / Update Employee Status | Yes | No | No | No |

---

## 5. Complete Feature Mapping

Each module maps its **frontend UI**, **backend API**, **database tables**, and **actual frontend persistence status**.

### 5.1 Authentication & Session
- **UI:** `src/pages/Login.jsx`
- **Features:**
  - User signup (`name`, `email`, `password` hashed with `bcrypt`).
  - User login with active-account check; returns 8-hour JWT token.
  - Token stored in browser `localStorage` under `assetflow_token`.
  - Authenticated session profile fetch (`GET /api/auth/me`).
  - Logout clears `localStorage` token and resets UI to login screen.
  - *Offline fallback:* If login API fails, `loginUser()` allows entering the UI with an in-memory fallback user (no DB persistence).
- **API:** `POST /api/auth/signup`, `POST /api/auth/login`, `GET /api/auth/me`
- **Tables:** `users`, `roles`
- **Frontend Persistence:** MySQL (signup/login) + `localStorage` (JWT token).

### 5.2 Dashboard Overview
- **UI:** `src/pages/Dashboard.jsx` (`DashboardOverview`, `StatCard`)
- **Features:**
  - Dark hero banner with organization name, signed-in user card, and quick actions (Register Asset, Allocate Asset, Book Resource, Raise Maintenance Request).
  - 6 KPI cards:
    - **Assets Available** (emerald)
    - **Assets Allocated** (cyan)
    - **Maintenance Today** (amber)
    - **Active Bookings** (rose)
    - **Pending Transfers** (dark/black card)
    - **Upcoming Returns** (indigo)
  - Operational snapshot panels: Overdue returns, Pending transfers, Maintenance queue, Unread notifications, and Recent activity log table (IST timestamps).
- **API:** `GET /api/dashboard/stats`, `GET /api/dashboard/summary`
- **Tables:** `assets`, `asset_allocations`, `transfer_requests`, `resource_bookings`, `maintenance_requests`, `notifications`, `activity_logs`

### 5.3 Organization Setup
- **UI:** `src/pages/OrgSetup.jsx` (Admin only)
- **Features:**
  - View/manage organization name, departments (with optional parent department & Active/Inactive status), asset categories, and employees.
  - Promote employees to higher roles (e.g., Department Head).
- **API:** `GET/POST /api/departments`, `PUT /api/departments/:id`, `PATCH /api/departments/:id/status`, `GET /api/employees`, `POST /api/employees/promote`, `PATCH /api/employees/:id/status`
- **Tables:** `departments`, `asset_categories`, `users`, `roles`
- **Frontend Persistence:** Reads employees & departments from MySQL on load; `completeSetup` and `promoteEmployee` currently update React state only.

### 5.4 Asset Directory
- **UI:** `src/pages/AssetDirectory.jsx`
- **Features:**
  - Register new assets with auto-generated `AF-XXXX` asset code (name, category, serial number, acquisition date & cost, condition, location, department, bookable toggle, notes).
  - Search by tag/name/location/serial number.
  - Filter by category, lifecycle status, department, and bookable flag.
  - View asset lifecycle, current holder, acquisition info, and allocation/maintenance context.
  - Activity log recorded in **IST (`YYYY-MM-DD HH:mm:ss IST`)** when adding an asset.
- **API:** `GET /api/assets`, `GET /api/assets/:id`, `POST /api/assets`, `PUT /api/assets/:id`, `PATCH /api/assets/:id/status`
- **Tables:** `assets`, `asset_categories`, `departments`
- **Frontend Persistence:** Creating an asset calls `POST /api/assets` and persists to MySQL.

### 5.5 Allocations & Transfers
- **UI:** `src/pages/AllocationsPage.jsx` + `src/components/modals/AllocationModal.jsx`
- **Features:**
  - Allocate available assets to employees with optional expected return date.
  - Conflict prevention: blocks allocating assets already `Allocated`, `Under Maintenance`, or not `Available`.
  - Overdue detection comparing expected return date against current **IST** date.
  - Request asset transfers between employees (prevents duplicate open requests).
  - Approve pending transfer requests and reassign custody.
  - Process asset returns.
- **API:** `GET /api/allocations/transfers`, `POST /api/allocations`, `POST /api/allocations/return`, `POST /api/allocations/transfer-request`, `POST /api/allocations/transfer-approve`
- **Tables:** `asset_allocations`, `transfer_requests`, `assets`, `users`
- **Frontend Persistence:** `allocateAsset` calls `POST /api/allocations` (persisted to MySQL). Transfer requests, approvals, and returns currently update React state only.

### 5.6 Resource Bookings
- **UI:** `src/pages/BookingsPage.jsx` + `src/components/modals/BookingModal.jsx`
- **Features:**
  - Book shared bookable resources (meeting rooms, projectors, vehicles) for a date and time slot.
  - Overlap validation preventing double-booking the same resource in conflicting time windows.
  - View upcoming/ongoing/completed/cancelled bookings.
  - Cancel bookings.
- **API:** `GET /api/bookings`, `POST /api/bookings`, `PUT /api/bookings/:id`, `PATCH /api/bookings/:id/cancel`
- **Tables:** `resource_bookings`, `assets`, `users`, `departments`
- **Frontend Persistence:** `addBooking` calls `POST /api/bookings` (persisted to MySQL). `cancelBooking` currently updates React state only.

### 5.7 Maintenance Workflow
- **UI:** `src/pages/MaintenancePage.jsx` + `src/components/modals/MaintenanceModal.jsx`
- **Features:**
  - Raise maintenance requests with asset, issue description, and priority (`Low`, `Medium`, `High`, `Critical`).
  - Multi-stage status tracking: `Pending` → `Approved` / `Rejected` → `Technician Assigned` → `In Progress` → `Resolved`.
  - Assign technician name and add resolution notes.
- **API:** `GET /api/maintenance`, `POST /api/maintenance`, `PATCH /api/maintenance/:id/status`, `PATCH /api/maintenance/:id/approve`, `PATCH /api/maintenance/:id/reject`, `PATCH /api/maintenance/:id/resolve`
- **Tables:** `maintenance_requests`, `assets`, `users`
- **Frontend Persistence:** Both `raiseMaintenance` (`POST /api/maintenance`) and `updateMaintenanceStatus` (`PATCH /api/maintenance/:id/status`) persist to MySQL.

### 5.8 Asset Audits
- **UI:** `src/pages/AuditPage.jsx` (Admin, Asset Manager, Department Head)
- **Features:**
  - Create audit cycles with name, department, location, start/end dates, and assigned auditors.
  - Mark individual audit items as `Verified`, `Missing`, or `Damaged` with remarks.
  - Close completed audit cycles.
- **API:** `GET /api/audits`, `GET /api/audits/:id`, `POST /api/audits`
- **Tables:** `audit_cycles`, `audit_cycle_auditors`, `audit_items`, `assets`, `users`
- **Frontend Persistence:** Audit creation, marking, and closing currently update React state only.

### 5.9 Reports & Analytics
- **UI:** `src/pages/ReportsPage.jsx` (Admin, Asset Manager, Department Head)
- **Features:**
  - Report KPI cards: Total Assets, Idle Assets, Utilized Assets, Bookable Resources.
  - Backend analytics endpoints for asset utilization, maintenance frequency, department summary, and booking heatmap.
- **API:** `GET /api/reports/summary`, `GET /api/reports/analytics`, `GET /api/reports/assets-utilization`, `GET /api/reports/maintenance-frequency`, `GET /api/reports/department-summary`, `GET /api/reports/booking-heatmap`
- **Tables:** Aggregated across `assets`, `asset_allocations`, `maintenance_requests`, `departments`, `resource_bookings`

### 5.10 Notifications & Activity Logs
- **UI:** `src/pages/NotificationsPage.jsx` and `ActivityLogsPage` (inside `src/pages/Dashboard.jsx`)
- **Features:**
  - Alerts for assignments, maintenance, bookings, transfers, overdue items, and audits.
  - Full chronological audit trail of actions across the system.
  - Timestamps displayed and generated in **IST (`YYYY-MM-DD HH:mm:ss IST`)**.
- **API:** `GET /api/notifications`, `PATCH /api/notifications/:id/read`, `GET /api/activity-logs`, `POST /api/activity-logs`
- **Tables:** `notifications`, `activity_logs`

---

## 6. Full REST API Reference

Base URL: `http://localhost:5001/api`

| Group | Method & Path | Auth / Role |
|---|---|---|
| **Auth** | `POST /auth/signup` | Public |
| | `POST /auth/login` | Public |
| | `GET /auth/me` | Authenticated |
| **Dashboard** | `GET /dashboard/stats` | Admin, Asset Manager, Dept Head |
| | `GET /dashboard/summary` | Admin, Asset Manager, Dept Head |
| **Departments** | `GET /departments` | Admin |
| | `POST /departments` | Admin |
| | `PUT /departments/:id` | Admin |
| | `PATCH /departments/:id/status` | Admin |
| **Employees** | `GET /employees` | Authenticated |
| | `POST /employees/promote` | Admin |
| | `PATCH /employees/:id/status` | Admin |
| **Assets** | `GET /assets` | Authenticated (supports `category_id`, `status`, `department_id`, `search`) |
| | `GET /assets/:id` | Authenticated |
| | `POST /assets` | Admin, Asset Manager |
| | `PUT /assets/:id` | Admin, Asset Manager |
| | `PATCH /assets/:id/status` | Admin, Asset Manager |
| **Allocations** | `GET /allocations/transfers` | Authenticated |
| | `POST /allocations` | Admin, Asset Manager |
| | `POST /allocations/return` | Authenticated |
| | `POST /allocations/transfer-request` | Authenticated |
| | `POST /allocations/transfer-approve` | Admin, Asset Manager, Dept Head |
| **Bookings** | `GET /bookings` | Authenticated |
| | `POST /bookings` | Authenticated |
| | `PUT /bookings/:id` | Authenticated |
| | `PATCH /bookings/:id/cancel` | Authenticated |
| **Maintenance** | `GET /maintenance` | Authenticated |
| | `POST /maintenance` | Authenticated |
| | `PATCH /maintenance/:id/status` | Authenticated |
| | `PATCH /maintenance/:id/approve` | Admin, Asset Manager, Dept Head |
| | `PATCH /maintenance/:id/reject` | Admin, Asset Manager, Dept Head |
| | `PATCH /maintenance/:id/resolve` | Admin, Asset Manager, Dept Head |
| **Audits** | `GET /audits` | Admin, Asset Manager, Dept Head |
| | `GET /audits/:id` | Admin, Asset Manager, Dept Head |
| | `POST /audits` | Admin, Asset Manager, Dept Head |
| **Reports** | `GET /reports/summary` | Admin, Asset Manager, Dept Head |
| | `GET /reports/analytics` | Admin, Asset Manager, Dept Head |
| | `GET /reports/assets-utilization` | Admin, Asset Manager, Dept Head |
| | `GET /reports/maintenance-frequency` | Admin, Asset Manager, Dept Head |
| | `GET /reports/department-summary` | Admin, Asset Manager, Dept Head |
| | `GET /reports/booking-heatmap` | Admin, Asset Manager, Dept Head |
| **Notifications** | `GET /notifications` | Authenticated |
| | `PATCH /notifications/:id/read` | Authenticated |
| **Activity Logs** | `GET /activity-logs` | Admin, Asset Manager, Dept Head |
| | `POST /activity-logs` | Authenticated |

---

## 7. Database Schema (`assetflow_db`)

Defined in `database/schema.sql` (14 InnoDB tables):

1. `roles` — Role definitions (`Admin`, `Asset Manager`, `Department Head`, `Employee`)
2. `departments` — Hierarchical departments (`parent_department_id` self-FK), status (`Active`, `Inactive`)
3. `asset_categories` — Asset categories (`Electronics`, `Furniture`, `Vehicles`, `Rooms`), status (`Active`, `Inactive`)
4. `users` — User accounts linked to `departments` and `roles`, status (`Active`, `Inactive`)
5. `assets` — Core asset registry (`asset_tag`, `serial_number`, `acquisition_date`, `acquisition_cost`, `condition_status`, `location`, `is_bookable`, `lifecycle_status`)
6. `asset_allocations` — Custody records (`Active`, `Returned`, `Overdue`, `Transferred`)
7. `transfer_requests` — Asset transfer workflow (`Requested`, `Approved`, `Rejected`, `Completed`)
8. `resource_bookings` — Shared resource reservations (`Upcoming`, `Ongoing`, `Completed`, `Cancelled`)
9. `maintenance_requests` — Repair tickets (`priority`: `Low`/`Medium`/`High`/`Critical`; `maintenance_status`: `Pending`, `Approved`, `Rejected`, `Technician Assigned`, `In Progress`, `Resolved`)
10. `audit_cycles` — Audit plans (`Planned`, `In Progress`, `Closed`)
11. `audit_cycle_auditors` — Many-to-many join between `audit_cycles` and auditor `users`
12. `audit_items` — Per-asset audit results (`Verified`, `Missing`, `Damaged`)
13. `notifications` — User alerts (`Asset Assigned`, `Maintenance Update`, `Booking Update`, `Transfer Update`, `Overdue Alert`, `Audit Alert`)
14. `activity_logs` — Action history (`CREATE`, `ALLOCATE`, `REQUEST`, `RAISE`, etc.)

---

## 8. Data Storage & Timestamp Behavior

| Data Type | Where Stored | When Stored |
|---|---|---|
| Initial sample records | MySQL (`assetflow_db`) | Once when `node setup_db.js` runs |
| New signups, assets, allocations, bookings, maintenance | MySQL (`assetflow_db`) | Immediately on form submit via API |
| Auth JWT token | Browser `localStorage` (`assetflow_token`) | On login; removed on logout |
| Org setup edits, role promotions, transfers, returns, booking cancellations, audits | React memory (`MockDataContext`) | Immediately in UI; resets on page refresh |

- **Timezone:** `formatISTTimestamp` and `formatISTDate` in `src/context/MockDataContext.jsx` format generated and API-fetched timestamps in **IST (`Asia/Kolkata`)** as `YYYY-MM-DD HH:mm:ss IST`.

---

## 9. Quick Start & Demo Accounts

### Environment (`.env`)
```env
PORT=5001
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=assetflow_db
JWT_SECRET=<your-random-secret>
VITE_API_URL=http://localhost:5001/api
```

### Run Commands
```bash
# One-time setup
npm install
brew services start mysql
npm run setup:db

# Terminal 1: Backend API (http://localhost:5001/api)
npm run dev

# Terminal 2: Frontend UI (http://localhost:5173/)
npm run frontend:dev

# Optional production frontend build (outputs to frontend/dist/)
npm run frontend:build
```

### Seeded Demo Accounts (`database/seed.sql`)
| Role | Email | Password |
|---|---|---|
| Admin | `admin@assetflow.com` | `hashed_admin_pw` |
| Asset Manager | `manager@assetflow.com` | `hashed_manager_pw` |
| Department Head | `head@assetflow.com` | `hashed_head_pw` |
| Employee | `ravi@assetflow.com` | `hashed_ravi_pw` |
| Employee | `priya@assetflow.com` | `hashed_priya_pw` |
| Employee (Auditor) | `auditor@assetflow.com` | `hashed_auditor_pw` |

---

## 10. Notable Implementation Notes & Gaps

- **Frontend-to-Backend Gap:** `MockDataContext.jsx` currently fetches `/api/categories` on load, though no `categoryRoutes.js` is mounted in `app.js`. Conversely, backend endpoints exist for transfers, returns, booking cancellation, audits, department updates, employee promotion, and notification read status, but those frontend actions currently only mutate local React state.
- **Seeded Password Handling:** `controllers/authController.js` checks bcrypt hashes first and falls back to plaintext equality so the placeholder passwords in `database/seed.sql` can log in directly.
- **Port Configuration:** `PORT=5001` is recommended on macOS because Control Center (AirPlay Receiver) binds port `5000`.
