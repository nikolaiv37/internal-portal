# Furniture Internal Finance Tracker

Private internal web app for a single furniture ecommerce business owner to track supplier invoices, VAT, and operational costs (fuel, driver, tolls, transport, unloading, other).

## Tech Stack

- Next.js (App Router) + TypeScript
- Tailwind CSS
- shadcn-style UI components (Radix + Tailwind)
- Prisma ORM
- SQLite
- Recharts
- react-hook-form + zod
- date-fns
- sonner (toasts)

## Core Domain

### Supplier
- Name, country, VAT number, contact details, notes
- Related purchases and expenses

### PurchaseEntry
- Supplier invoice/payment ledger
- Net, VAT, gross, currency, exchange rate, amount in BGN
- Payment status: `PAID`, `UNPAID`, `PARTIAL`

### ExpenseEntry
- Additional operational costs by date/week
- Type: `FUEL`, `DRIVER`, `TOLL`, `TRANSPORT`, `UNLOADING`, `OTHER`
- Optional links to supplier and purchase entry
- Original currency + BGN conversion preserved

## Pages

- `/` Dashboard
- `/suppliers` Suppliers CRUD + searchable list
- `/suppliers/[id]` Supplier detail with related purchases/expenses
- `/purchases` Purchases CRUD + filters + detail dialog
- `/expenses` Expenses CRUD + filters
- `/reports` Date/supplier reports with weekly and monthly grouping
- CSV export endpoint: `/api/reports/export`

## Features

- Clean responsive admin layout with sidebar + header
- Summary cards for paid/unpaid/expenses/total monthly cost
- Recharts visualizations:
  - Monthly goods vs expenses
  - Supplier spend split
- Searchable/filterable tables
- Dialog-based create/edit forms
- Zod validation client + server
- Toast notifications for create/update/delete
- Confirmation dialogs before delete
- Empty states and loading skeletons
- CSV export based on current report filters

## Quick Start

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy environment file:
   ```bash
   cp .env.example .env
   ```
3. Generate Prisma client:
   ```bash
   npm run prisma:generate
   ```
4. Create/update SQLite schema:
   ```bash
   npm run prisma:push
   ```
5. Seed sample data (2 Greek suppliers + purchases + expenses):
   ```bash
   npm run prisma:seed
   ```
6. Start development server:
   ```bash
   npm run dev
   ```

Open `http://localhost:3000`.

## Scripts

- `npm run dev` - start dev server
- `npm run build` - production build
- `npm run start` - run production server
- `npm run lint` - lint checks
- `npm run prisma:generate` - generate Prisma client
- `npm run prisma:push` - sync schema to SQLite
- `npm run prisma:migrate` - create migration
- `npm run prisma:seed` - seed database

## Database

- Prisma schema: `prisma/schema.prisma`
- Seed script: `prisma/seed.ts`
- SQLite DB file: `prisma/dev.db`

## Extension Points

The codebase is intentionally simple for future growth:

- Add file attachments (invoice PDFs) on `PurchaseEntry`
- Add invoice document storage metadata
- Add authentication layer if needed later
- Add report presets and recurring exports
- Add richer analytics (per supplier trend, payable forecasts)
# internal-portal
