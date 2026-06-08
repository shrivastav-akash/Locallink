# LocalLink — Technical Requirements Document (V1)

**Status:** Draft for review
**Companion to:** LocalLink PRD (V1)
**Guiding principles:** Optimize for long-term stability and operability. Prefer boring, well-supported technology. Build a monolith with clean module boundaries, not a distributed system. Delegate anything sensitive (payments, KYC) to specialists. Do not build for scale we don't have.

---

## 1. System Architecture Overview

LocalLink V1 is a **modular monolith**: a single deployable backend service organized into clear internal modules, fronted by a web app, backed by a single managed PostgreSQL database, with payments, OTP, email, and file storage delegated to third parties.

```mermaid
flowchart TD
    subgraph Client
      A[Customer Web App<br/>SSR storefront + discovery]
      B[Seller Dashboard<br/>store/catalog/orders]
    end
    A & B --> LB[Load Balancer / CDN]
    LB --> API[Backend Monolith<br/>identity · catalog · discovery · cart · orders · payments]
    API --> DB[(PostgreSQL<br/>managed, PITR backups)]
    API --> OBJ[Object Storage + CDN<br/>product images]
    API <--> PAY[Payment Aggregator<br/>orders · split settlement · refunds · KYC]
    API --> OTP[SMS/OTP Provider]
    API --> MAIL[Transactional Email]
    PAY -- webhooks --> API
```

**Why a monolith, explicitly:** the hard part of this product is not request volume — it's correctness of money and orders. A monolith keeps order/payment logic in a single transaction boundary against one ACID database, which is exactly where reliability lives. Microservices would introduce network calls, eventual consistency, and distributed transactions to a problem that doesn't have them yet. We keep the modules logically separated (identity, catalog, discovery, cart, orders, payments) so any one can later be extracted into its own service without a rewrite, but we ship one process.

**Recommended stack (the principles matter more than the exact picks):**
- **Backend:** A single typed, mainstream framework — recommend **TypeScript + NestJS** (or equivalently Django/FastAPI). Strong typing and a mature ecosystem are the long-term-stability levers.
- **Database:** **PostgreSQL** (managed — RDS / Cloud SQL). One primary, with PITR backups from day one.
- **Frontend:** **Next.js (React)** so storefront/product pages get **server-side rendering** — discovery and local SEO are part of the value prop, so those pages must be crawlable and fast.
- **Hosting:** A managed platform (ECS/Fargate, Render, Railway, or Fly) running stateless app containers behind a load balancer. No Kubernetes.

---

## 2. Frontend Responsibilities

Two surfaces, ideally one Next.js codebase with role-gated routes (avoids duplicate auth/UI plumbing):

**Customer storefront & discovery (SSR):**
- Render store pages (`/store/<slug>`) and product pages server-side for SEO and fast first paint.
- Location capture (city/pincode) and location-scoped browse/search/filter UI.
- Cart UI enforcing the **single-seller** rule (switching stores warns/replaces the active cart).
- Checkout: address entry, pickup/delivery choice, and handoff to the aggregator's hosted/embedded payment UI.
- Order history and status views.

**Seller dashboard (authenticated SPA-style):**
- Store profile setup; product CRUD with the in-stock/out-of-stock toggle.
- Guided KYC + bank-linking flow (rendered by the aggregator's SDK/redirect — see §6).
- Incoming order queue; status transitions (Accept/Reject → Ready/Dispatched → Completed); refund trigger on reject.

**The frontend does NOT:** compute totals, prices, or fees authoritatively (always recomputed server-side), trust its own "payment succeeded" callback (server confirms via webhook), or hold any card/bank data (handled by the aggregator's UI).

---

## 3. Backend Responsibilities

Organized as modules within the monolith:

- **Identity & Access:** signup/login (phone/email + OTP), session issuance, role resolution (customer vs. store owner), rate limiting on auth/OTP.
- **Catalog:** stores, categories, products, images, availability state.
- **Discovery:** location-scoped store/product listing, category filter, search (Postgres full-text / trigram in V1).
- **Cart:** single-seller cart lifecycle; server-side validation of availability and prices.
- **Orders:** order creation, the authoritative **order state machine**, fulfilment mode, price/detail snapshotting.
- **Payments:** aggregator integration — create payment orders, **verify and idempotently process webhooks**, trigger refunds, reconcile.
- **Notifications:** transactional email/SMS on key events (order placed, accepted, rejected/refunded).
- **Cross-cutting:** structured logging, error monitoring, input validation, authorization checks on every store/order-scoped resource.

**Authoritative rules the backend owns:** all money math (in integer minor units), all state transitions, all ownership checks (a seller can only touch their own store/orders; a customer only their own orders/cart).

---

## 4. Database Schema Proposal

PostgreSQL. **Money is stored as integers in minor units (paise)** — never floats. Order line items snapshot product details so historical orders are immutable even if a product is edited or archived.

| Table | Key columns | Notes |
|---|---|---|
| `users` | id, phone (unique), email (unique, nullable), password_hash (nullable if OTP-only), name, created_at | One row per person; both customers and sellers |
| `stores` | id, owner_user_id → users, name, **slug (unique)**, category_id → categories, description, logo_url, city, pincode, status (`DRAFT`/`PUBLISHED`/`SUSPENDED`), **kyc_status**, **payment_account_id** (aggregator linked-account ref), delivery_mode (`PICKUP`/`FLAT_FEE`), flat_delivery_fee, created_at | A user with a store = a seller |
| `categories` | id, name, slug | Small, mostly static |
| `products` | id, store_id → stores, name, description, **price_amount** (int, paise), currency (`INR`), **in_stock** (bool), status (`ACTIVE`/`ARCHIVED`), created_at, updated_at | Availability toggle, not quantity |
| `product_images` | id, product_id → products, url, position | ≥1 image per product |
| `addresses` | id, user_id → users, line1, line2, city, pincode, contact_phone, is_default | For delivery orders |
| `carts` | id, user_id → users, store_id → stores, updated_at | One active cart per (user, store); enforces single-seller |
| `cart_items` | id, cart_id → carts, product_id → products, quantity | Price NOT snapshotted here — only at order time |
| `orders` | id, **order_number** (human ref), customer_user_id → users, store_id → stores, **status** (enum, see below), subtotal_amount, delivery_fee_amount, total_amount, currency, fulfilment_mode, delivery_address_id (nullable), placed_at, updated_at | Core entity |
| `order_items` | id, order_id → orders, product_id (nullable ref), **product_name_snapshot, unit_price_snapshot**, quantity, line_total | Immutable snapshot |
| `payments` | id, order_id → orders, aggregator_order_id, aggregator_payment_id, amount, currency, status (`CREATED`/`CAPTURED`/`FAILED`), method, raw_payload (jsonb), created_at, updated_at | One logical payment attempt per order |
| `refunds` | id, payment_id → payments, order_id → orders, aggregator_refund_id, amount, status, reason, created_at | Refund tracking |
| `webhook_events` | id, **aggregator_event_id (unique)**, event_type, payload (jsonb), status, processed_at | **Idempotency ledger** — the safety net for payment correctness |

**Order status enum (state machine in §0 of Orders module):**
`PENDING_PAYMENT → PAID → ACCEPTED → DISPATCHED → COMPLETED`, plus terminal/branch states `PAYMENT_FAILED`, `REJECTED`, `CANCELLED`, `REFUNDED`. Transitions are enforced server-side; illegal transitions are rejected.

**Key indexes:** `stores(slug)`, `stores(city, pincode, status)` (discovery), `products(store_id, status)`, `orders(customer_user_id)`, `orders(store_id, status)`, `webhook_events(aggregator_event_id)` unique.

**Deliberately NOT modeled in V1:** product variants/SKUs, quantity inventory, reviews, wishlists, messages, coupons. Adding these later is additive, not a migration of existing tables.

---

## 5. API Structure

REST over HTTPS, JSON, versioned under `/api/v1`. Resource-oriented, no GraphQL (unnecessary at this scope). Representative endpoints:

| Domain | Endpoint | Purpose |
|---|---|---|
| Auth | `POST /auth/otp/request`, `POST /auth/otp/verify` | Phone/email OTP login |
| Auth | `POST /auth/logout`, `GET /auth/me` | Session lifecycle, current user |
| Stores | `POST /stores`, `PATCH /stores/{id}`, `POST /stores/{id}/publish` | Seller store setup |
| Stores | `GET /stores/{slug}` | Public storefront (SSR) |
| Catalog | `POST /stores/{id}/products`, `PATCH /products/{id}`, `PATCH /products/{id}/availability` | Seller catalog mgmt |
| Discovery | `GET /discover/stores?city=&pincode=&category=&q=` | Location-scoped browse/search |
| Cart | `GET /cart`, `POST /cart/items`, `PATCH /cart/items/{id}`, `DELETE /cart/items/{id}` | Single-seller cart |
| Orders | `POST /orders` | Create order from cart (status `PENDING_PAYMENT`) |
| Orders | `GET /orders/{id}`, `GET /orders` | Customer/seller views (authz-scoped) |
| Orders | `POST /orders/{id}/accept` `/reject` `/dispatch` `/complete` | Seller transitions |
| Payments | `POST /payments/checkout` | Create aggregator payment order, return token |
| Payments | `POST /payments/refund` | Seller/admin-initiated refund |
| Webhooks | `POST /webhooks/payments` | **Aggregator → us; signature-verified, idempotent** |

**Conventions for stability:** consistent error envelope, idempotency keys accepted on `POST /orders` and `POST /payments/checkout`, pagination on all list endpoints, every store/order resource guarded by ownership checks.

---

## 6. Authentication & Payment Authorization Strategy

**A note on "SSO across stores":** because all stores live on one platform under path-based slugs (one domain, one app), this is *not* a cross-domain SSO problem — it's ordinary platform auth. One account inherently works everywhere. We avoid the entire OAuth-federation rabbit hole.

**User auth:**
- Phone/email + **OTP** (per PRD), with optional password later.
- **Server-set httpOnly, Secure, SameSite cookies** holding a session reference — not JWTs in localStorage (avoids XSS token theft and gives us instant revocation). Sessions stored server-side (DB table or Redis when added).
- CSRF protection on state-changing requests; **rate limiting** on OTP request/verify and login.
- **Authorization** is simple role + ownership: a user is a "seller" if they own a `stores` row; every store/order/product mutation checks `owner_user_id == current_user` (or `customer_user_id` for orders).

**Payments & KYC — the critical security boundary:**
- LocalLink **never stores card, bank account, or KYC documents.** Seller onboarding redirects into the aggregator's KYC/bank-linking flow; we persist only the returned **linked-account ID** and **kyc_status**. This keeps us at minimal PCI scope (SAQ-A) and removes the highest-risk data from our systems entirely.
- Payment confirmation is **never** trusted from the client. Flow: create order (`PENDING_PAYMENT`) → create aggregator payment order → client pays via aggregator UI → **aggregator webhook** (signature-verified) flips order to `PAID`. We reconcile against the aggregator API as a backstop.
- **Webhook idempotency** via the `webhook_events` ledger: events can arrive duplicated or out of order; we dedupe on `aggregator_event_id` and apply each effect once. This single mechanism prevents double-fulfilment and double-refunds — the most damaging failure modes.
- Settlement routes directly to the seller's linked account (honoring the PRD's "money goes to the seller"); a platform fee, if introduced, is a configured split.

---

## 7. Third-Party Dependencies

| Concern | Dependency | Why / scope |
|---|---|---|
| Payments, split settlement, refunds, **KYC** | Payment aggregator (Razorpay Route / Cashfree Easy Split) | Core. Removes PCI + KYC custody from us |
| Phone OTP | SMS/OTP provider (MSG91 / aggregator's SMS / Twilio) | Auth |
| Transactional email | SES / Postmark / SendGrid | Order confirmations, status updates |
| Image storage + delivery | Object storage (S3/GCS) + CDN (or Cloudinary) | Product photos |
| Location normalization | Static India pincode→city dataset | V1 only needs city/pincode mapping — **no maps/geocoding API** (that's a V2 delivery-calc concern) |
| Error monitoring | Sentry | Cheap, high-value operability |
| Hosting + DB | Managed PaaS + managed Postgres | Offload ops |

**Dependency principle:** every third party is replaceable behind an internal interface (a `PaymentProvider` port, an `Email` port, etc.), so swapping a vendor is a module change, not a rewrite.

---

## 8. Scalability Considerations

Sized honestly for the launch (one city, tens of sellers), with clear, cheap upgrade paths so we never have to rewrite:

- **Vertical first, horizontal when needed.** App containers are **stateless** (session state in DB/Redis), so scaling out is just running more containers behind the load balancer. No architectural change required.
- **Database:** a single managed Postgres handles this workload comfortably for a long time. Add **read replicas** for discovery/read traffic only when metrics demand it. **Do not shard** — there is no scenario at this product's near-term scale that justifies it.
- **Caching & SSR:** CDN-cache product images and public storefront pages; this absorbs most read load before it reaches the app. Add **Redis** for sessions/hot reads when a single instance's memory/session needs outgrow the DB.
- **Search:** Postgres full-text/trigram search is sufficient for V1. Introduce a dedicated search engine (Meilisearch/OpenSearch) only if catalog size and query complexity outgrow it.
- **Payment webhooks:** processed synchronously and idempotently in V1. If event volume grows, move processing to a background **job queue/worker** (the `webhook_events` ledger already makes this safe) — an internal refactor, not a redesign.
- **Evolvable boundaries:** because modules (identity / catalog / discovery / orders / payments) are cleanly separated, the hottest one can later be extracted into its own service with its own datastore without disturbing the rest.
- **Observability from day one:** structured logs, basic metrics (request latency, payment success rate, webhook lag), Sentry, and **automated PITR backups + periodic restore drills**. At this scale, operational maturity buys far more stability than architectural sophistication.

**Deliberately NOT building (anti-overengineering list):** microservices, Kubernetes, event sourcing/CQRS, message brokers, multi-region, GraphQL, a separate search cluster, or a custom payments/KYC stack. Each is reconsidered only against a concrete, measured bottleneck — never preemptively.

---

## 9. Open Technical Questions
1. **Final aggregator choice** — gated on which one offers the smoothest split-settlement + low-friction KYC for small sellers in the launch city.
2. **Platform fee mechanics** — once the PRD's revenue-model question is decided, confirm whether it's a settlement split, a separate charge, or a seller subscription billed outside the order flow.
3. **OTP-only vs. optional password** — start OTP-only; revisit if sellers want faster repeat logins on the dashboard.
