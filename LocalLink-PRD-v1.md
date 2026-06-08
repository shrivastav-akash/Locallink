# LocalLink — Product Requirements Document (V1)

**Status:** Draft for review
**Owner:** Product
**Scope of this doc:** V1 only. V2/V3 ideas are captured in the roadmap section but are explicitly out of scope for build.

---

## 1. Problem Statement

Small local businesses (kirana shops, boutiques, home bakers, furniture makers, repair services) overwhelmingly sell in person, over WhatsApp, or via Instagram DMs. They have no web storefront, and standing up one alone is too expensive and technical.

Their two realistic alternatives both fail them:

- **Big marketplaces** (Amazon, Flipkart, etc.) take significant commission, own the customer relationship, bury small sellers under large ones, and flatten their brand into a generic listing.
- **DIY website builders** (Shopify, Wix) solve the storefront but give them *zero discovery* — a local customer will never find them.

Customers, meanwhile, have no single place to discover and buy from shops *near them*. They either go in-person or default to national e-commerce, and local supply stays invisible.

**LocalLink's bet:** give a local business its own branded storefront *and* a shared discovery surface, while keeping money flowing directly to the seller's bank account rather than through a platform-held wallet. The platform provides reach and rails, not a commission tollbooth on every rupee.

> **Key tension to resolve up front (see §6):** "payments go directly to the seller, no middleman" and "a trustworthy marketplace with order tracking and refunds" are partially in conflict. The resolution drives most of the payment design.

---

## 2. Target Users

**Primary seller — "the unlisted local shop owner"**
- Runs a single physical or home-based business in one city.
- Low-to-moderate digital literacy; comfortable with WhatsApp and UPI, not with hosting or DNS.
- Currently takes orders manually; loses sales when not reachable and has no way to be discovered by new customers.
- Success for them = more orders and a presence they control, without paying a big commission.

**Primary customer — "the local shopper"**
- Lives in the same city; wants to support / buy from nearby businesses.
- Wants one account and one checkout, not a new signup per shop.
- Cares about: is it available, can I trust it, when do I get it.

**Explicitly not a V1 target:** multi-city chains, large retailers, B2B/wholesale buyers, sellers outside India (V1 assumes India + UPI + INR).

---

## 3. Payment & "Direct to Seller" Decision

This deserves its own section because it constrains everything else.

A literal interpretation — customer pays the seller's UPI ID peer-to-peer, platform never touches the money — **cannot be supported in V1**, because:
- The platform gets no programmatic confirmation that payment succeeded, so it can't reliably mark orders paid, track them, or trigger fulfilment.
- Refunds, disputes, and failed-payment recovery become manual and untrustworthy.

**Recommended V1 model: payment aggregator with direct seller settlement.**
- Use an aggregator that supports route/split settlement (e.g., Razorpay Route, Cashfree, PhonePe).
- Customer pays via UPI/card; funds **settle directly into the seller's linked bank account** (minus aggregator fees), *not* into a platform wallet.
- The platform receives a payment-success webhook → can confirm orders, track status, and surface failures.
- This honors the spirit of "direct to seller / no platform holding funds" while remaining operable.

**Consequence:** seller onboarding requires **bank account + KYC** (legally mandatory for aggregator onboarding). This is non-negotiable and must be designed into the seller flow, not bolted on.

**Open business-model question (flagged, not solved here):** if the platform takes no transaction commission, how does it earn? Likely a flat seller subscription or a small platform fee layered on the aggregator. This affects whether we add a platform fee line to the split. *Needs a decision before launch but does not block design.*

---

## 4. Core User Flows (V1)

### 4.1 Seller onboarding & store setup
1. Seller signs up (phone/email + OTP).
2. Enters business profile: store name, category, city, pincode, logo, short description.
3. Completes payment setup: links bank account + completes KYC via the aggregator's flow.
4. Store gets a clean URL slug: `locallink.com/store/<slug>` (path-based, see Non-Goals re: subdomains).
5. Adds products (name, price, photo, description, availability).
6. Publishes store → store becomes discoverable.

### 4.2 Customer discovery & purchase
1. Customer signs up once (single account, works across all stores).
2. Sets/detects location (city or pincode).
3. Browses stores near them; filters by category; opens a store; views products.
4. Adds items to cart — **single-seller cart only** (one order = one seller; see Edge Cases).
5. Checks out: confirms delivery/pickup choice and address.
6. Pays via the aggregator; funds settle to that seller.
7. Receives order confirmation and can view order status.

### 4.3 Seller order management
1. Seller is notified of a new paid order.
2. Sees order details and customer-provided fulfilment info.
3. Updates status: Accepted → Ready/Dispatched → Completed (or Rejected, triggering refund).
4. Toggles product availability as stock changes.

---

## 5. Feature List

### V1 (MVP — build this)

| Area | Feature | Notes |
|---|---|---|
| Identity | Single customer account (SSO across all stores) | Core to the "one account" promise |
| Identity | Seller account + business profile | Separate role from customer |
| Onboarding | Store creation with slug URL | Path-based, not subdomain |
| Onboarding | Bank account linking + KYC via aggregator | Required for payments |
| Catalog | Add/edit products (name, price, 1+ photo, description) | Keep minimal |
| Catalog | Availability toggle (in stock / out of stock) | *Not* full quantity inventory |
| Discovery | Location-based store browsing (city/pincode) | The "local" in LocalLink — essential |
| Discovery | Category filter + store/product search | Basic |
| Cart/Checkout | Single-seller cart + checkout | No multi-seller cart in V1 |
| Payments | Direct-settlement payment via aggregator | See §3 |
| Orders | Order confirmation + status tracking (customer + seller) | Status enum only |
| Orders | Seller accept/reject + refund on reject | Refund via aggregator |
| Fulfilment | Flat delivery fee OR pickup, set per store by seller | No distance/fuel calc in V1 |

### V2 (next, out of scope here)
Reviews & ratings; wishlist; in-app customer↔seller messaging; automated delivery-cost calculation; quantity-based inventory; seller analytics dashboard.

### V3 (experimental, out of scope)
Per-store AI chatbots; AR product visualization.

**Deliberately cut from V1** (per "no unnecessary features"): custom per-seller subdomains, custom seller email hosting, multi-seller cart, delivery logistics/fleet, ratings, messaging, AI, AR, promotions/coupons.

---

## 6. Edge Cases (V1 must handle)

- **Item goes out of stock between add-to-cart and checkout** → block payment, notify customer, prompt to remove item.
- **Payment succeeds but seller can't fulfil** → seller rejects → automatic refund via aggregator; order marked Cancelled.
- **Payment fails or is abandoned mid-checkout** → no order created; cart preserved; clear retry path.
- **Customer and seller in different cities** → still allowed (delivery), but discovery defaults to nearby; long-distance fulfilment is the seller's responsibility (flat fee or pickup).
- **Seller starts onboarding but doesn't finish KYC** → store cannot be published; products can be drafted but not sold.
- **Duplicate store slugs / name collisions** → enforce unique slug; auto-suffix or prompt to change.
- **Seller unlinks/changes bank account** → settlements pause for new orders until re-verified; in-flight orders unaffected.
- **Customer enters incomplete delivery info** → checkout validation blocks payment.
- **Multiple items from different sellers** → user must check out per seller (V1 limitation, communicated in UI).
- **Refund timing** → set and surface expected refund window per the aggregator's SLA; don't promise instant.

---

## 7. Non-Goals (V1)

- **Pure peer-to-peer UPI with no aggregator** — rejected (no payment confirmation; see §3).
- **Custom subdomains per seller** (`store.locallink.com`) — adds DNS/SSL/infra cost for marginal V1 value; use path slugs instead.
- **Custom email addresses for sellers** — out of scope entirely; not a marketplace function.
- **Delivery logistics, courier integration, or live delivery-cost calculation** — sellers self-manage fulfilment in V1.
- **Multi-seller cart / unified basket across stores.**
- **Quantity-tracked inventory, low-stock alerts, variants/SKUs** — only a binary availability toggle in V1.
- **Reviews, wishlist, messaging, AI, AR** — later versions.
- **The platform holding funds / acting as escrow.**

---

## 8. Success Metrics

**North Star:** Number of **completed local orders per week** (a paid, fulfilled order between a customer and a local seller). It captures both sides of the marketplace working together.

**Supply-side (the hard side for any marketplace):**
- Seller activation rate: % of signups that publish a store with ≥1 product *and* complete KYC.
- Time-to-first-sale: median time from store publish to first completed order.
- Active sellers: stores receiving ≥1 order in the last 30 days.

**Demand-side:**
- Customer activation: % of signups that place ≥1 order.
- Repeat purchase rate: % of customers with ≥2 orders in 60 days (signals real utility, not novelty).
- Discovery-to-store conversion: % of browse sessions that open a store and reach checkout.

**Trust/health:**
- Payment success rate; order rejection/refund rate (high rejection = supply quality problem).
- KYC completion drop-off (a key onboarding-funnel leak).

**Guardrail:** support contacts per 100 orders (rising = the direct-payment/refund model is confusing or failing).

---

## 9. Open Questions (resolve before launch)
1. Revenue model: seller subscription vs. small platform fee on the split? (Affects payment configuration.)
2. Which aggregator best supports route settlement + low onboarding friction for small sellers in our launch city?
3. Launch city and seed strategy: how do we get the first ~20–50 sellers live before opening to customers (cold-start)?

---

## 10. Suggested V1 Sequencing
1. Auth + roles (customer/seller) and single-account SSO.
2. Seller store creation + product catalog with availability toggle.
3. KYC + bank linking + aggregator integration.
4. Location-based discovery + store/product browse.
5. Single-seller cart → checkout → direct-settlement payment.
6. Order status + seller accept/reject + refund.

Ship 1–5 to a single launch city with a hand-recruited seller cohort before broadening.
