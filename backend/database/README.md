# AssetFlow Database

This folder contains the MySQL schema, sample seed data, and complete feature-to-table documentation for AssetFlow.

## Files

- `schema.sql` — Creates the `assetflow_db` database and 14 relational InnoDB tables with foreign keys, enums, and indexes.
- `seed.sql` — Inserts sample roles, departments, categories, users, assets, allocations, transfers, bookings, maintenance requests, audit cycles, notifications, and activity logs.
- `feature-mapping.md` — Full project architecture, RBAC matrix, API reference, and module-to-table mapping.

## Setup

From the project root (after configuring `.env` and starting MySQL):

```bash
npm run setup:db
```

This executes `backend/setup_db.js`, which runs `schema.sql` followed by `seed.sql`.
