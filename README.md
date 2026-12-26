# AssetFlow — Enterprise Asset Management System

AssetFlow is a full-stack asset management web application built with **React**, **Vite**, **Node.js/Express**, and **MySQL**. It streamlines asset registration, allocation, transfers, shared resource bookings, maintenance workflows, audits, and reporting with role-based access control (RBAC).

---

## Key Features

- **Authentication & RBAC:** JWT-based login/signup (`bcrypt` password hashing) with four roles — `Admin`, `Asset Manager`, `Department Head`, and `Employee`.
- **Dashboard Overview:** Live KPI cards (available/allocated assets, maintenance queue, active bookings, pending transfers, upcoming/overdue returns), unread notifications, and activity logs.
- **Asset Directory:** Register assets with auto-generated `AF-XXXX` tags, track lifecycle statuses (`Available`, `Allocated`, `Reserved`, `Under Maintenance`, `Lost`, `Retired`, `Disposed`), and search/filter by category, department, status, or bookable flag.
- **Allocations & Transfers:** Assign assets with duplicate-custody conflict prevention, overdue return tracking, transfer request/approval workflows, and return processing.
- **Shared Resource Bookings:** Reserve bookable rooms, projectors, and vehicles with time-slot overlap validation.
- **Maintenance Tracking:** Raise repair tickets with priority levels (`Low`–`Critical`) and track status from `Pending` through `Approved`, `Technician Assigned`, `In Progress`, and `Resolved`.
- **Asset Audits:** Plan audit cycles, assign auditors, record item verification (`Verified`, `Missing`, `Damaged`), and close cycles.
- **Reports & Analytics:** Utilization, maintenance frequency, department summaries, and booking heatmap endpoints.
- **Notifications & Activity Logs:** Real-time alerts and chronological audit trails formatted in **IST (`Asia/Kolkata`)**.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite 5, Tailwind CSS |
| **Backend** | Node.js, Express 4, Joi, CORS, dotenv |
| **Auth** | JSON Web Tokens (`jsonwebtoken`), `bcrypt` |
| **Database** | MySQL (`mysql2/promise`, 14 relational InnoDB tables) |

---

## Project Structure

```text
├── package.json                # Shared scripts & dependencies
├── .env.example                # Environment variables template
├── backend/
│   ├── app.js                  # Express app & route mounting
│   ├── server.js               # Server entry point
│   ├── setup_db.js             # Database schema & seed runner
│   ├── config/db.js            # MySQL connection pool
│   ├── controllers/            # Request handlers & Joi validation
│   ├── models/                 # MySQL data-access layer
│   ├── routes/                 # 12 REST API route modules
│   ├── middleware/             # JWT auth, RBAC guards, error handler
│   ├── utils/apiResponse.js    # Standardized JSON responses
│   └── database/
│       ├── schema.sql          # 14-table InnoDB schema
│       ├── seed.sql            # Sample roles, users, assets & workflows
│       └── feature-mapping.md  # Detailed API, schema & module mapping
└── frontend/
    ├── index.html              # HTML root
    ├── vite.config.js          # Vite + React SWC config
    └── src/
        ├── api/client.js       # Fetch wrapper with Bearer JWT support
        ├── context/            # Global state & IST timestamp utilities
        ├── app/                # AppShell, Sidebar, Topbar
        ├── components/modals/  # Allocation, Booking & Maintenance modals
        └── pages/              # Dashboard, Assets, Allocations, Bookings,
                                # Maintenance, Audits, Reports, OrgSetup, Login
```

---

## Getting Started

### Prerequisites
- **Node.js** 18+
- **MySQL** 8+

### 1. Clone & install dependencies
```bash
git clone https://github.com/parshwa-dasadiya/AssetFlow.git
cd AssetFlow
npm install
```

### 2. Configure environment variables
Copy `.env.example` to `.env` and update values for your local MySQL setup:
```bash
cp .env.example .env
```

```env
PORT=5001
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=assetflow_db
JWT_SECRET=your_jwt_secret_here
VITE_API_URL=http://localhost:5001/api
```

> On macOS, AirPlay Receiver uses port `5000`, so `PORT=5001` is recommended.

### 3. Initialize the database
Make sure MySQL is running (on macOS: `brew services start mysql`), then run:
```bash
npm run setup:db
```
This runs `backend/setup_db.js`, creates `assetflow_db`, applies `backend/database/schema.sql`, and loads sample data from `backend/database/seed.sql`.

### 4. Start the app
Run the backend and frontend in two separate terminals:

**Terminal 1 — Backend API (`http://localhost:5001/api`):**
```bash
npm run dev
```

**Terminal 2 — Frontend UI (`http://localhost:5173/`):**
```bash
npm run frontend:dev
```

Open **http://localhost:5173/** in your browser.

---

## Demo Accounts

Seeded by `backend/database/seed.sql` for local testing:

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
| `npm run setup:db` | Create and seed the MySQL database (`backend/setup_db.js`) |
| `npm run dev` | Start backend API with `nodemon` |
| `npm start` | Start backend API with `node` |
| `npm run frontend:dev` | Start Vite development server |
| `npm run frontend:build` | Build production frontend bundle to `frontend/dist/` |

---

## Documentation

For the full RBAC matrix, REST API reference, database schema breakdown, and module-by-module feature mapping, see [backend/database/feature-mapping.md](backend/database/feature-mapping.md).
