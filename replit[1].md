# Hostel Inventory Management System (HIMS)

A full-stack enterprise-grade inventory management system for university/college hostels with multi-hostel support, RBAC, and real-time analytics.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL`, `SESSION_SECRET`

**Default admin login:** admin@hims.edu / Admin@123

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5 (port 8080, proxied to `/api`)
- DB: PostgreSQL + Drizzle ORM (`lib/db`)
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec in `lib/api-spec`)
- Frontend: React + Vite + wouter + shadcn/ui + recharts + axios
- Auth: SHA256 token (localStorage `hims_token`), Bearer in Authorization header
- Build: esbuild (CJS bundle)

## Where things live

- `lib/db/src/schema/` — all 12 DB schemas (users, hostels, rooms, categories, items, assets, transactions, students, issuances, vendors, purchaseOrders, maintenance)
- `lib/db/src/schema/index.ts` — central export of all schemas
- `lib/api-spec/openapi.yaml` — OpenAPI 3.0 spec (source of truth for API contracts)
- `lib/api-client-react/src/generated/` — generated hooks and Zod schemas (do not edit)
- `artifacts/api-server/src/routes/` — all Express route handlers
- `artifacts/api-server/src/lib/auth.ts` — SHA256 token generation + verification
- `artifacts/api-server/src/middlewares/authMiddleware.ts` — Bearer token middleware
- `artifacts/hostel-ims/src/pages/` — all 13 frontend pages
- `artifacts/hostel-ims/src/lib/api.ts` — axios instance with Bearer token interceptor

## Architecture decisions

- **Token-based auth (not session cookies):** SHA256 token stored in localStorage, sent as `Authorization: Bearer`. Chosen for API simplicity; setAuthTokenGetter also wires generated hooks.
- **Dual HTTP client strategy:** Frontend pages use direct axios (`lib/api.ts`) for flexibility; generated React Query hooks (via `setAuthTokenGetter`) are available for future use.
- **Multi-hostel data model:** Items and assets can be scoped to a specific hostel or shared (hostelId nullable). Dashboard/reports respect hostel filter.
- **Password hashing:** SHA256 with static salt `"hims_salt_2024"` — development only; replace with bcrypt for production.
- **Express 5 wildcards:** Routes use `/{*splat}`, params checked with `Array.isArray`.

## Product

- **Dashboard:** Live KPIs (inventory value, low stock, occupancy, maintenance, pending POs), charts, stock alerts, recent activity
- **Inventory:** Full CRUD for items with stock levels, category/hostel filtering, low-stock alerts
- **Assets:** Individual asset tracking with serial numbers, warranty, condition, assignment
- **Students:** Registration, room assignment, issuance history
- **Issuances:** Issue items to students, track returns, damage charges
- **Rooms:** Occupancy tracking per hostel, room types (single/double/triple/suite)
- **Maintenance:** Ticket lifecycle (open → assigned → in_progress → completed)
- **Purchase Orders:** Multi-line PO creation, approval workflow (draft → pending → approved → ordered → received)
- **Vendors:** Supplier management with GST, ratings, spend analytics
- **Categories:** Inventory classification with item counts
- **Reports:** 4 exportable reports (Inventory, Assets, Procurement, Student Issuances) with CSV export
- **Users:** RBAC with 7 roles (super_admin, hostel_admin, store_manager, warden, maintenance_staff, auditor, student)

## Gotchas

- Always run `pnpm --filter @workspace/api-spec run codegen` after changing `openapi.yaml`
- Run `pnpm --filter @workspace/db run push` after schema changes (dev only)
- `purchaseOrderItemsTable` is a separate table exported from `lib/db/src/schema/purchaseOrders.ts`
- Numeric DB fields may return as strings — use `parseFloat()` / `parseInt()` in route handlers
- `ilike` from drizzle-orm for case-insensitive search; `sql` template for aggregates

## User preferences

_Populate as needed._

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
