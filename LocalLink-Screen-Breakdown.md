# LocalLink — V1 Screen Breakdown & UX Spec

**Companion to the Figma file:** https://www.figma.com/design/g0gGM0ZJmIzmT2LGkPtZc9
**Design principles:** minimal, clean, scalable · usability over decoration · mobile-first (390px frames; responsive web is the same hierarchy widened, per the SSR storefront in the TRD).

---

## Design System (foundation)

**Type — Inter only.** Display 24–28 Bold · Section 18 Semi Bold · Body 15 Regular · Body-strong 15 Medium · Caption 13 · Label 12.
**Color — restrained, one accent.** Ink `#111827` · Muted `#6B7280` · Line `#E5E7EB` · Surface `#F3F4F6` · **Accent (teal) `#0D9488`** · Success `#166534` · Warning `#92400E`/`#FEF3C7` · Danger `#DC2626`.
**Spacing** 4 / 8 / 12 / 16 / 20 / 24. **Radius** inputs 8 · cards & buttons 12 · pills 999.
**Why:** near-black primary actions + a single teal accent keep the UI calm and let product photography (the only color on the page) carry the visual interest. Everything is auto-layout so it scales to web widths without rework.

**Shared components:** AppBar · BottomNav · SearchField · Chip · Pill/StatusBadge · Button (primary / secondary / ghost / disabled) · Input · SegmentedControl · QuantityStepper · Toggle · StoreCard · ProductRow · OrderCard · SummaryRow · StatusTimeline · Banner · EmptyState · IconBadge.

---

## Screen List (16)

**Customer (8):** 01 Login/OTP · 02 Discovery · 03 Store · 04 Product · 05 Cart · 06 Checkout · 07 Order placed · 08 Order status.
**Seller (3):** 09 Orders queue · 10 Store + KYC setup · 11 Products / catalog.
**States (5):** 12 Empty cart · 13 Empty discovery · 14 Payment failed · 15 Item sold out · 16 OTP invalid.

---

## Per-Screen Breakdown

Format per screen: **Layout hierarchy** (top → bottom) · **Key components** · **Interaction logic**.

### 01 — Login / OTP
- **Hierarchy:** wordmark → "Welcome" + subtitle → phone Input → primary "Send OTP" → helper caption → divider → "Set up your store" (seller entry).
- **Components:** AppBar, Input, Button (primary + secondary).
- **Logic:** OTP-only, no password. "Send OTP" → code-entry state (see 16 for error variant). Seller and customer share one identity; "Set up your store" routes an existing account into seller onboarding (10).

### 02 — Discovery
- **Hierarchy:** AppBar (wordmark + location pill) → SearchField → category Chips → "Near you" → StoreCard list → BottomNav.
- **Components:** AppBar, Chip (active/default), StoreCard (logo, name, category·distance, open/closed StatusBadge).
- **Logic:** Results are scoped to the location pill (city/pincode). Only `PUBLISHED` stores appear. Tapping a card → Store (03). Empty result → state 13.

### 03 — Store
- **Hierarchy:** back → store header (logo, name, category·distance·hours) → fulfilment line (delivery fee / pickup) → ProductRow list (with dividers) → sticky cart bar.
- **Components:** ProductRow (in-stock vs out-of-stock variant), sticky CartBar.
- **Logic:** Out-of-stock rows are de-emphasized and show "Notify me" instead of "+ Add" (no add path). Adding an item from a *different* store prompts to replace the cart (single-seller rule). Cart bar appears only when the cart has items for this store.

### 04 — Product
- **Hierarchy:** back → image → name → price → stock StatusBadge → description → QuantityStepper → "Add to cart" → "Sold by … / View store".
- **Components:** QuantityStepper, Button (primary), StatusBadge.
- **Logic:** Stepper is bounded at 1. "Add to cart" disabled when out of stock. "View store" returns to 03.

### 05 — Cart
- **Hierarchy:** back → store-context label → line items (img, name, unit×qty, price, Remove) → divider → SummaryRows (subtotal, delivery) → Total → single-store note → "Proceed to checkout".
- **Components:** cart line item, SummaryRow, Button.
- **Logic:** **One store per order**, stated inline. Totals always recomputed server-side. Removing the last item → state 12. Availability is re-checked on entry; a now-out-of-stock item triggers state 15.

### 06 — Checkout
- **Hierarchy:** back → "Fulfilment" SegmentedControl (Delivery / Pickup) → address card (Change) → "Payment" row → SummaryRows + Total → "Pay ₹—" → secure-redirect caption.
- **Components:** SegmentedControl, address card, payment row, Button.
- **Logic:** Pickup hides the address card and zeroes delivery. Payment copy makes the model explicit ("paid directly to the seller, securely"). "Pay" hands off to the aggregator's secure screen; the order is created as `PENDING_PAYMENT` and only advances to `PAID` on the verified webhook — the UI never self-confirms. Failure → state 14.

### 07 — Order placed
- **Hierarchy:** centered success IconBadge → "Order placed!" → reassurance copy → order/paid summary card → "Track order" → "Back to home".
- **Logic:** Shown only after webhook-confirmed payment. "Track order" → 08.

### 08 — Order status
- **Hierarchy:** back (order #) → store·fulfilment → StatusTimeline → items SummaryRows → Total.
- **Components:** StatusTimeline (done / current / todo).
- **Logic:** Timeline mirrors the backend order state machine (Placed → Accepted → Dispatched → Completed). A rejected order shows a Rejected/Refunded state with the refund-window note (copy reused from 14's reassurance pattern).

### 09 — Seller · Orders queue
- **Hierarchy:** store name + open StatusBadge → SegmentedControl (Orders / Products) → "New" OrderCards (Accept / Reject) → "In progress" OrderCards (status + "Mark dispatched") → BottomNav (Orders/Products/Store/Payouts).
- **Components:** OrderCard (new / accepted / completed variants).
- **Logic:** Accept/Reject are the seller's order-state transitions; Reject triggers an automatic refund. Only paid orders surface here.

### 10 — Seller · Store + KYC setup
- **Hierarchy:** back → **verification Banner (pending)** → store fields (name, category, description) → fulfilment SegmentedControl → delivery-fee Input → Bank & KYC row (status badge) → "Complete verification" → "Save & publish" (disabled).
- **Components:** Banner (warn), Input, SegmentedControl, Button (primary + disabled).
- **Logic:** **Publish is gated on KYC.** Until bank/KYC is verified, the store stays private and "Save & publish" is disabled, with the banner explaining why. KYC/bank details are entered in the aggregator's flow, not stored by LocalLink.

### 11 — Seller · Products / catalog
- **Hierarchy:** "Products" + "+ Add" → SegmentedControl (Products active) → ProductRows with Toggle → BottomNav.
- **Components:** product management row, Toggle (availability), Pill.
- **Logic:** Toggle flips in-stock/hidden instantly (the availability toggle, not quantity inventory). "+ Add" opens the product editor (create/edit reuses the same form).

---

## Empty States

| Screen | Trigger | Message & action |
|---|---|---|
| 12 Empty cart | No items in cart | "Your cart is empty" → **Explore shops** |
| 13 Empty discovery | No published stores for location | "No shops here yet" + try-elsewhere copy → **Change location** |
| (Catalog, seller) | New store, no products | Reuse EmptyState: "No products yet" → **Add product** |
| (Orders, seller) | No orders | Reuse EmptyState: "No orders yet" + reassurance |

**Pattern:** neutral IconBadge → title → one supportive sentence → a single primary action. Never a dead end — every empty state offers the next step.

---

## Error States

| Screen | Trigger | Behaviour |
|---|---|---|
| 14 Payment failed | Aggregator returns failure / payment abandoned | Danger IconBadge, "You haven't been charged, your cart is saved" → **Try again** / **Back to cart**. No order is created. |
| 15 Item sold out | Item goes out of stock between cart and pay | Warning IconBadge, names the removed item and shows the updated total → **Review cart**. Blocks payment until acknowledged. |
| 16 OTP invalid | Wrong code entered | Inline: red-bordered code fields + "Incorrect code. N attempts left." + **Resend code**. Field-level, not a full-screen error. |
| Generic (network/server) | Request fails | Inline retry affordance with a plain message; never a raw error code. |

**Principles for errors:** say what happened in plain language, reassure about money ("you haven't been charged"), preserve the user's work (cart, entered data), and always give a recovery action. Field-level problems (OTP) stay inline; flow-blocking problems (payment) get a full screen.

---

## Notes for handoff
- Every frame is built with auto-layout, so the same hierarchy reflows to tablet/desktop web widths — widen the container and the storefront/discovery lists become multi-column grids; the component set does not change.
- States 12–16 are the variants most often skipped in a rushed build; they are specified here precisely because they carry the product's trustworthiness.
- Components map 1:1 to the backend contracts in the TRD (single-seller cart, publish-gated-on-KYC, webhook-driven order status), so design and engineering share one mental model.
