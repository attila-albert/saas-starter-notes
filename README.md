# SaaS starter notes

The decisions you make in the first week of a small SaaS, written down so you (or your AI coding agent) do not have to re-decide them on every task. Each section ends with the default I would pick for a solo builder.

From Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app), a desktop app that runs your AI subscription with agents that plan, build and check.

## Contents

1. [Stack](#stack)
2. [Accounts and login](#accounts-and-login)
3. [Billing](#billing)
4. [Email](#email)
5. [Hosting and deploys](#hosting-and-deploys)
6. [The boring pages](#the-boring-pages)
7. [What to skip at first](#what-to-skip-at-first)

## Stack

Pick what you can debug at 2 a.m. An AI agent writes any stack; you still have to read it.
**Default:** one framework for front and back end, one Postgres database, TypeScript.

## Accounts and login

Do not build password storage yourself. Use a hosted auth provider or your framework's maintained auth library. Offer email magic link plus one social login.
**Default:** hosted auth with row-level security on every table from day one.

## Billing

Decide early whether you sell to businesses abroad. If yes, a merchant of record handles VAT and sales tax for you.
**Default:** merchant of record, one plan, monthly, with a free trial. See [`billing-checklist.md`](billing-checklist.md).

## Email

Transactional email (sign-up, receipts, password) and marketing email are different jobs. Set up SPF, DKIM and DMARC before the first send.
**Default:** one transactional provider, a `support@` address that reaches a human.

## Hosting and deploys

Every push to main deploys; every pull request gets a preview URL.
**Default:** a platform with preview deploys; database backups switched on and tested once.

## The boring pages

Pricing, terms, privacy, refund policy, contact, status. Missing ones cost trust and get you rejected by payment providers.

## What to skip at first

Teams and roles, usage-based pricing, a mobile app, dark mode, i18n. Add them when a paying customer asks.

## Write it down for your agent

Put these decisions in your agent instructions file (`CLAUDE.md`, `AGENTS.md`) so every task starts from them. See [`agent-decisions-template.md`](agent-decisions-template.md).

## License

MIT
