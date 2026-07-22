# DukanIQ — System Design Doc (v1)

## 1. Problem Statement
Pakistani SME shopkeepers track sales/inventory on paper or basic registers. They lack:
- Real-time visibility into profit/loss and cash flow
- Automated inventory tracking (stockouts, dead stock)
- Any AI-assisted insight into *why* the business is trending up/down

**DukanIQ** is a mobile-first SaaS that lets a shop owner log sales, expenses, and inventory in seconds, then get plain-language AI insights ("Your profit dropped 12% in June because cooking oil purchase costs rose") on a web dashboard.

## 2. Actors / Roles
| Role | Permissions |
|---|---|
| Owner | Full access: all branches, billing, reports, staff management |
| Staff/Cashier | Create invoices, view own branch inventory, no financial reports |
| (Future) Accountant | Read-only financial reports, export |

RBAC enforced at API middleware level — never trust the client for role checks.

## 3. Core Entities (MVP)
- **User** (id, name, email, password_hash, role, business_id)
- **Business** (id, name, owner_id, currency, subscription_tier)
- **Branch** (id, business_id, name, address) — supports multi-branch later
- **InventoryItem** (id, branch_id, name, sku, unit, cost_price, sale_price, qty_on_hand, reorder_level)
- **Invoice** (id, branch_id, customer_name?, total, tax, status, created_by)
- **InvoiceItem** (id, invoice_id, inventory_item_id, qty, unit_price, subtotal)
- **LedgerEntry** (id, business_id, account, debit, credit, ref_type, ref_id, created_at) — double-entry, explained in database-erd.md
- **Subscription** (id, business_id, stripe_customer_id, tier, status, renews_at)
- **AIInsight** (Mongo) (id, business_id, type, summary, generated_at, source_query)

## 4. High-Level Architecture

```mermaid
flowchart LR
    RN[React Native App] -->|REST/JSON, JWT| API[Node.js API]
    WEB[React Web Dashboard] -->|REST/JSON, JWT| API
    API --> PG[(PostgreSQL\nTransactional Data)]
    API --> MONGO[(MongoDB\nLogs + AI history)]
    API --> REDIS[(Redis\nCache + Queues)]
    API -->|internal HTTP| AI[FastAPI AI Service]
    AI --> VDB[(Vector DB\npgvector/Chroma)]
    AI --> LLM[LLM Provider]
    API --> STRIPE[Stripe]
    API --> QUEUE[BullMQ Workers] --> NOTIFY[Push/Email/SMS]
```

## 5. Key Flow: Create Invoice (sequence)

```mermaid
sequenceDiagram
    participant Cashier as RN App
    participant API
    participant PG as PostgreSQL
    participant Queue as BullMQ/Redis

    Cashier->>API: POST /invoices {items, customer}
    API->>API: Validate JWT + RBAC (staff can create)
    API->>PG: BEGIN TRANSACTION
    API->>PG: Insert Invoice + InvoiceItems
    API->>PG: Decrement InventoryItem.qty_on_hand
    API->>PG: Insert LedgerEntry (debit: cash/receivable, credit: sales)
    API->>PG: COMMIT
    API->>Queue: enqueue "invoice.created" job
    Queue-->>Cashier: Push notification "Invoice #123 created"
    API-->>Cashier: 201 {invoice}
```

**Industry note:** invoice creation touches 3 tables — always wrap in a DB transaction. If any step fails, the whole thing rolls back. This is the #1 place junior devs introduce data corruption bugs.

## 6. Non-Functional Requirements (Week 1 targets, will expand)
- Auth: JWT access (15min) + refresh token (7d, httpOnly cookie)
- All monetary values stored as integers (paisa/cents) — never floats
- API rate limiting via Redis (per-user, per-IP)
- Structured JSON logging from day 1 (not console.log)
- Every entity has `created_at`, `updated_at`, soft-delete via `deleted_at`


## 7. Out of Scope for MVP (Week 1-4)
- Multi-currency, multi-language UI, offline conflict resolution (v2)
- Full accounting (VAT/FBR compliance) — noted as future integration point given your Azgard9 experience with FBR IRIS
