# Decisions log

Newest first. One entry per decision: date, decision, reason.

## 2026-12-03: Project purpose and stack
- Decision: Oud Wind is an online perfume shop; the first goal is the MVP in docs/mvp-plan.md (browse, cart, Stripe payment, confirmation email, simple admin). Stack: one Next.js app (App Router, TypeScript) with Tailwind, Prisma on PostgreSQL, Stripe Checkout, Resend, Cloudinary, hosted on Vercel. One repository, not separate frontend and backend repos.
- Reason: Next.js serves pages and server code from one deploy, so a split would only add CORS, cross-domain admin auth, two deploys and duplicated types. Business logic lives in `src/lib/services/` so an API can be split out later if a second client needs one. This replaces the team's default Vite + Express layout for this project.

## 2026-12-03: MVP plan fixes before building
- Decision: Order gets `trackingNumber`, `shippedAt`, `stripePaymentIntentId` and `needsReview`; the header drops "Promotions" and links "New Launches" to `/shop?sort=newest`; the webhook is idempotent and flags an order (instead of failing) if stock went negative; sales tax and hazmat shipping rules are open questions to settle before launch.
- Reason: the admin "shipped" email needs a stored tracking number, refunds need the payment intent, Stripe can resend events, and two customers can buy the last bottle at once. Perfume is restricted for air shipping, which affects the shipping policy.
