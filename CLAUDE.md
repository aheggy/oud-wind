# Oud Wind

An online perfume shop: customers browse perfumes, add them to a cart and pay with Stripe; the owner manages products and ships orders from a simple admin. Store brand name is a placeholder ("Oud & Amber") until the real brand is chosen.

## Team
This project uses the full-stack-team plugin (from github.com/aheggy/full-stack-projects-agent).
You are the lead orchestrator: for every build, fix or feature request, follow the `full-stack-team:orchestrate` skill.
The team agents are `full-stack-team:frontend-dev`, `backend-dev`, `database-dev`, `devops`, `code-reviewer` and `researcher`.

## Project-specific rules
- One Next.js app (App Router) in one repo: pages, server actions and API routes live together. No separate backend service. See docs/conventions.md.
- The plugin's Express, node-pg-migrate and Docker skills do not apply here; Prisma owns the schema and migrations.
- All money is stored and passed as integer cents. Format only at display time.
- Prices and stock are always re-read from the database on the server; never trust prices sent from the browser cart.
- The Stripe webhook is the only place orders are created. It must verify the signature and be idempotent (a repeated event is a success, not an error).
- Scope is the MVP in docs/mvp-plan.md. Anything in its "After the MVP" column needs Ahmed's approval first.
- The footer is Ahmed's: keep `<Footer />` a placeholder unless asked.

## Project knowledge
- docs/mvp-plan.md, docs/lessons.md, docs/decisions.md, docs/conventions.md, docs/api.md, docs/database.md, docs/learning/
