# Conventions

Shared rules so every agent writes code the same way. Change this file only with Ahmed's approval, and log the change in docs/decisions.md.

## Project layout (planned)
One Next.js app (App Router, TypeScript). Pages and server code share the repo and the deploy.
```
src/app/(shop)/            public pages: home, shop, product, cart, about, policies
src/app/order/success/     thank-you page
src/app/admin/             admin pages (login required)
src/app/api/checkout/      POST: validate cart, create Stripe Checkout Session
src/app/api/stripe/webhook/ POST: Stripe webhook, creates orders
src/components/            reusable components (PascalCase.tsx)
src/lib/                   prisma.ts, stripe.ts, email.ts, env.ts, money.ts
src/lib/services/          business logic (products, orders, shipping); no React, no Next.js imports
prisma/schema.prisma       the schema; migrations in prisma/migrations/
prisma/seed.ts             sample products
tests/e2e/                 Playwright tests
docs/                      plan, api.md, database.md, decisions.md, lessons.md, learning/
```
Pages and route handlers stay thin: they call `src/lib/services/`. That keeps the logic testable and makes a separate API easy to split out later if a second client (for example a mobile app) ever needs one.
If the real project ends up different, update this section to match.

## Libraries (proposed, awaiting Ahmed's approval)
| Purpose | Library |
|---|---|
| Framework | Next.js (current stable, App Router), React, TypeScript |
| Styling | Tailwind CSS |
| Database | PostgreSQL 16 (Neon or Supabase) |
| ORM and migrations | Prisma |
| Input validation | zod |
| Payments | Stripe Checkout (stripe SDK) |
| Email | Resend |
| Images | Cloudinary |
| Unit tests | Vitest, @testing-library/react |
| End-to-end tests | Playwright |
| Hosting | Vercel |
| Runtime | Node 22 |

## Naming
- Files: kebab-case for modules (`cart-store.ts`); React components: PascalCase (`ProductCard.tsx`). Next.js special files keep their names (`page.tsx`, `route.ts`, `layout.tsx`).
- Variables and functions: camelCase. Constants: UPPER_SNAKE_CASE.
- Prisma models: PascalCase singular (`OrderItem`); fields: camelCase. Map to snake_case plural tables and columns with `@@map` / `@map` so the database follows the team's SQL naming.
- URLs: kebab-case (`/shop/gift-sets`, `/api/stripe/webhook`).

## Server code
- Admin changes use server actions; each one checks the admin session first.
- Route handlers (`route.ts`) only for things called from outside the app or from client fetches: checkout and the Stripe webhook.
- Validate every input with zod at the boundary (server action, route handler).
- JSON errors: `{ "error": { "code": "VALIDATION_ERROR", "message": "Readable text" } }` with the right HTTP status (400, 401, 403, 404, 409, 500).
- Never return stack traces, Prisma or SQL errors to the client.
- Money: integer cents everywhere; one `formatPrice(cents)` helper in `src/lib/money.ts`.

## Environment
- Every variable is read and checked in `src/lib/env.ts` (zod) and listed in `.env.example`.
- The app fails fast at startup if a required variable is missing.
- Only variables prefixed `NEXT_PUBLIC_` reach the browser; never put a secret behind that prefix.

## Tests
- Unit tests next to the code, named `*.test.ts(x)`, run with Vitest.
- Services in `src/lib/services/` have unit tests; checkout and the webhook have tests that cover bad input and repeated events.
- Each test checks one behaviour and has a name that says what it checks.

## Git
- Commit messages: short imperative subject (`Add product page`), then a blank line and the why.
