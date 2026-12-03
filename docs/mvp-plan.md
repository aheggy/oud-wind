# Perfume Shop — MVP Plan

The smallest version of the perfume store that can take real orders. Everything else waits until after launch.

> Brand placeholder: **"Oud & Amber"**. Replace it with your own name, logo, and photos.

---

## 1. MVP Goal

A customer can **find a perfume → add it to cart → pay → get a confirmation email**, and you can **see and ship the order**.

**Success criteria**
- First real paid order completed
- Site loads in under 3 seconds on a phone
- You can add or edit products without touching code

---

## 2. In Scope vs Out of Scope

| ✅ In the MVP | ❌ After the MVP |
|---|---|
| Home page | Customer accounts & order history |
| Shop page with filters (gender, size) + sort | Wishlist |
| Product detail page | Reviews |
| Cart (drawer + cart page) | Rewards points |
| Checkout with Stripe (cards, Apple Pay, Google Pay) | Verify Product (authenticity codes) |
| Order confirmation email | Newsletter 5% coupon |
| Simple admin: products + orders | Arabic / RTL, multi-currency |
| Shipping, Returns, Terms, Privacy pages | Live search, promotions page |
| Your own footer (slot left for it) | Analytics beyond basic GA4 |

---

## 3. Pages

```
/                    Home
/shop                All products (filters + sort + pagination)
/shop/men            Men
/shop/women          Women
/shop/unisex         Unisex
/shop/gift-sets      Gift sets
/product/:slug       Product detail
/cart                Cart
/checkout            Redirects to Stripe Checkout
/order/success       Thank-you page
/about               About
/policies/shipping   Shipping Policy
/policies/returns    Returns & Exchanges
/policies/terms      Terms & Conditions
/policies/privacy    Privacy Policy
/admin               Admin (login required)
```

### Header
Announcement bar ("Free shipping on orders over $75") · Logo · New Launches (`/shop?sort=newest`) · Shop · About · Cart icon with count

(Promotions is after the MVP, so it is not in the header yet.)

### Home
Hero banner · Shop by category (Men / Women / Unisex / Gift Sets) · Best sellers (8 products) · New launches (4 products)

### Shop
- Filters: **Gender**, **Size**, **Price range**
- Sort: A–Z, Price low→high, Price high→low, Newest
- Grid: 4 columns desktop, 2 mobile, 12 per page
- Card: image, name, price (sale price with the old price crossed out), "Sale"/"New" badge, **Add to cart**

### Product
Image gallery · name · price · size selector · quantity · Add to cart · fragrance notes (top / heart / base) · description · related products

### Footer
`<Footer />` placeholder — **you'll design it yourself**.

---

## 4. Tech Stack

| Part | Choice | Why |
|---|---|---|
| App (pages + server) | **Next.js, current stable (App Router) + Tailwind CSS**, one repo | Fast, SEO-friendly, easy to deploy |
| Database | **PostgreSQL** (Supabase or Neon free tier) | Free to start |
| ORM | **Prisma** | Simple schema + migrations |
| Payments | **Stripe Checkout** | Hosted payment page, no card data on your server |
| Images | **Cloudinary** (free tier) | Resizing + CDN |
| Email | **Resend** | Order confirmation emails |
| Admin | Simple `/admin` pages; one admin password (hash in env) + signed session cookie | No extra service needed |
| Hosting | **Vercel** | Free tier, deploys from GitHub |

> **No-code option:** If you'd rather not code, Shopify (Dawn theme) covers this whole MVP in a few days for about $39/month.

---

## 5. Database (MVP only)

```prisma
model Product {
  id          String    @id @default(cuid())
  slug        String    @unique
  name        String
  gender      Gender
  category    String            // men | women | unisex | gift-sets
  description String
  notesTop    String[]
  notesHeart  String[]
  notesBase   String[]
  images      String[]
  isNew       Boolean   @default(false)
  isFeatured  Boolean   @default(false)
  variants    Variant[]
  createdAt   DateTime  @default(now())
}

model Variant {
  id        String  @id @default(cuid())
  product   Product @relation(fields: [productId], references: [id])
  productId String
  size      String          // 30ml, 50ml, 100ml, 2pc
  sku       String  @unique
  price     Int             // in cents
  salePrice Int?
  stock     Int     @default(0)
}

model Order {
  id              String      @id @default(cuid())
  email           String
  name            String
  address         Json
  status          OrderStatus @default(PAID)
  subtotal        Int
  shipping        Int
  total           Int
  stripeSessionId String      @unique
  stripePaymentIntentId String?        // needed for refunds
  trackingNumber  String?
  shippedAt       DateTime?
  needsReview     Boolean     @default(false) // stock went negative or other problem
  items           OrderItem[]
  createdAt       DateTime    @default(now())
}

model OrderItem {
  id        String @id @default(cuid())
  order     Order  @relation(fields: [orderId], references: [id])
  orderId   String
  variantId String
  name      String
  size      String
  qty       Int
  price     Int
}

enum Gender      { MEN WOMEN UNISEX }
enum OrderStatus { PAID SHIPPED CANCELLED REFUNDED }
```

---

## 6. How Checkout Works

1. The cart is stored in the browser (localStorage)
2. "Checkout" → server checks prices and stock in the database → creates a **Stripe Checkout Session**
3. Customer pays on Stripe's page (it collects the shipping address)
4. Stripe sends a **webhook** (`checkout.session.completed`) → server verifies the signature, creates the Order, lowers stock, and sends the confirmation email
   - Idempotent: if an Order with that `stripeSessionId` already exists, return 200 and do nothing (Stripe can resend events)
   - If stock would go below zero, still create the Order but set `needsReview` so the admin sees it
5. Customer lands on `/order/success`

**Shipping rule:** flat $7.99; free over $75 (US only for the MVP)

**Open questions before launch**
- Sales tax: turn on Stripe Tax (`automatic_tax`) or decide not to collect yet
- Hazmat: perfume is restricted for air shipping; confirm carrier rules (ground only?) and reflect them in the Shipping Policy

---

## 7. Admin (MVP)

- Login with one admin password (stored as a hash in an environment variable)
- **Products:** add / edit / delete, upload images, set sizes, prices, and stock
- **Orders:** list, view details, mark as Shipped (sends a "your order shipped" email with tracking number)

---

## 8. Task List

### Week 1 — Foundation
- [ ] Create Next.js project + Tailwind + Prisma + database
- [ ] Database schema + seed 12 sample products
- [ ] Layout: header, announcement bar, footer slot
- [ ] Home page
- [ ] Shop page with filters, sort, pagination
- [ ] Product page

### Week 2 — Selling
- [ ] Cart (drawer + page, update qty, remove)
- [ ] Stripe Checkout + webhook → create order
- [ ] Order confirmation email (Resend)
- [ ] Success page
- [ ] Admin: login, products CRUD, image upload
- [ ] Admin: orders list + mark shipped

### Week 3 — Launch
- [ ] Policy pages + About
- [ ] SEO: titles, meta descriptions, sitemap.xml, product JSON-LD
- [ ] Mobile testing (iPhone + Android)
- [ ] Full test order in Stripe test mode
- [ ] Connect domain, switch Stripe to live keys
- [ ] Add real products and launch

---

## 9. Launch Checklist

- [ ] Domain + SSL working
- [ ] Every product has photo, price, size, stock, SKU
- [ ] Test order: pay → webhook → order in admin → email received
- [ ] Stripe live mode on, business details filled in
- [ ] Policy pages published
- [ ] Google Search Console + sitemap submitted
- [ ] GA4 installed

---

## 10. Monthly Cost to Start

| Item | Cost |
|---|---|
| Vercel, Supabase/Neon, Cloudinary, Resend (free tiers) | $0 |
| Domain | ~$12/year |
| Stripe | 2.9% + 30¢ per order |
| **Total fixed** | **~$1/month** |

---

## 11. After the MVP (next order)

1. Customer accounts + order history
2. Newsletter signup with 5% first-order coupon
3. Reviews
4. Rewards points
5. Verify Product (authenticity codes)
6. Arabic / RTL
