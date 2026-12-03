# Oud Wind

Online perfume shop: Next.js (App Router) + Tailwind + Prisma/PostgreSQL + Stripe Checkout, hosted on Vercel.

- MVP plan: [docs/mvp-plan.md](docs/mvp-plan.md)
- Conventions and layout: [docs/conventions.md](docs/conventions.md)
- Decisions: [docs/decisions.md](docs/decisions.md)

## Working with the agent team
This project uses the `full-stack-team` Claude Code plugin. Each computer that opens the project must install it once (user scope), then start a new session:

```
/plugin install full-stack-team@aheggy-agents
```

`.claude/settings.json` registers the marketplace and enables the plugin, but does not install it.
