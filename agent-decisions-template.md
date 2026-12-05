# Project decisions (read before every task)

- Stack: <framework>, <language>, Postgres
- Auth: <provider>; every table has row-level security
- Billing: <provider>, one plan, <price>/month, <n>-day trial
- Email: <provider>; from address <...>
- Deploys: push to main = production; PRs get previews
- Never: store passwords, log card data, commit .env files
- Out of scope for now: teams, i18n, mobile app
