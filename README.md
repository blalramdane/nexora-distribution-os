# NEXORA Distribution OS

NEXORA Distribution OS is a vertical SaaS operating system for field distribution businesses, starting with electrical tools / home-appliance distribution in Egypt.

## Core workflow

**Supplier → Warehouse → Vehicle → Trip → Route → Customer → Sale → Collection → Return → Settlement**

## Product principles

- Vehicle is a first-class Mobile Warehouse.
- Trip is a first-class business object.
- Inventory is ledger-based.
- Transactions are atomic, auditable, and idempotent.
- Field operations are Offline-first.
- Customer and Supplier ledgers are connected to operational transactions.
- Minimal-click data entry is a product requirement.
- WhatsApp is a communication layer, not the source of truth.
- AI is added after reliable transactional data exists.
- The legacy system is a future migration source, not an architecture dependency.

## Current status

The first vertical slice is built: the API, the ledger and the field PWA.

- Laravel 13 API (PHP 8.3, Sanctum) with 17 domain controllers: auth, catalog, customers, suppliers, purchases, sales, returns, payments, inventory, locations, trips, trip loading, trip settlement, field, sync and dashboard
- 9 migrations covering identity, catalog, parties, locations, transactions, sync and projections, plus reference-data and Egypt-geography seeders
- Feature tests over the money paths: transaction posting, offline sync idempotency, tenant isolation, party-balance projections, purchase costing and trip route planning
- Next.js 16 and TypeScript PWA with a Dexie/IndexedDB sync queue, plus Playwright tests for offline sync and installability
- CI workflows for backend and frontend

Still ahead: PDF invoices, maps, the reports layer and the remaining MVP screens.

### Source of Truth

1. `docs/architecture/MASTER_BLUEPRINT_v1.md`
2. `docs/architecture/DOMAIN_MODEL_ERD_v1.md`
3. `docs/architecture/TRANSACTION_ENGINE_v1.md`
4. `docs/architecture/UX_SCREEN_ARCHITECTURE_v1.md`

### NEXORA context

The `docs/brain/` directory contains the current NEXORA company/product/growth context used while designing this vertical.

## Next engineering gate

Before production feature coding:

**Technical Implementation Architecture v1**

It must lock:
- repository structure
- Laravel modules
- database migrations
- API contracts
- services/commands
- events/outbox
- PWA architecture
- IndexedDB schema
- sync protocol
- testing strategy
- CI/CD
- security
- observability

## Product roadmap

### MVP
- Catalog
- Customers / Suppliers
- Warehouses / Vehicles
- Purchases / Returns
- Sales / Returns
- Payments / Allocations
- Inventory ledger
- Customer/Supplier ledgers
- Vehicle loading
- Trips / Settlement
- Field PWA
- Offline sync
- Basic maps
- PDF invoices
- Dashboard / reports
- Audit log

### Later
- Official WhatsApp API
- Route optimization
- Smart Load
- Customer intelligence
- Forecasting
- Profit intelligence
- Advanced vertical templates

## Architecture direction

**Modular Monolith + Transaction Engine + Ledger Projections + Offline Sync**

The system should be implemented as a reusable NEXORA core plus Distribution-specific modules, not as an isolated one-off ERP.
