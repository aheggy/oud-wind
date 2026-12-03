# API contract

Owned by backend-dev. frontend-dev builds only against this file. Any API change updates this file first.
Error format and naming rules: see docs/conventions.md.

Pages read data directly through `src/lib/services/` in server components, and admin changes go through server actions, so only the routes below are HTTP endpoints. List each server action under "Server actions" with its input and who may call it.

<!-- No routes yet. Planned: POST /api/checkout, POST /api/stripe/webhook. Copy this template for each route:

## METHOD /api/path
- Purpose:
- Auth: none | admin | Stripe signature
- Request body / query:
  ```json
  {}
  ```
- Response 200:
  ```json
  {}
  ```
- Errors: 400 VALIDATION_ERROR (when ...), 404 NOT_FOUND (when ...)
-->

## Server actions
<!-- None yet. Format: `actionName(input)` - file, auth, what it changes. -->
