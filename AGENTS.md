<!-- repo-minder:shared-review-rules:start -->

## When to stop and ask Jaime

Stop and ask only when a mistake would be hard to undo or would reach beyond Jaime's own projects:

- **Reaches other people:** email or messages to anyone but Jaime, public posts or comments, publishing a package, or putting Janine's unpublished work or contact details anywhere new.
- **Could lock Jaime out:** nameserver or DNSSEC changes, mail records (MX, SPF, DKIM, DMARC), 2FA, and anything in Enter's (`app-auth`) sign-in, sessions, signing keys or client registration.
- **Loses data for good:** deleting data that has no verified backup, force-pushing or rewriting `main`, and deleting originals (like Janine's photos in R2).
- **Spends money:** purchases, new paid plans or subscriptions, and financial accounts.

Everything else is yours to do without asking, including:

- Creating, rotating and storing secrets and tokens for Jaime's projects. Never print them. Keep them in Bitwarden, Keychain or the platform's secret store, and note what you did in the PR or `docs/operations.md`.
- Cloudflare resources: Workers, D1, R2, KV, custom domains, Access apps and policies, and DNS records other than the ones listed above.
- GitHub settings: rulesets, branch settings, variables, Actions secrets and runners.
- Database migrations, including destructive ones, once you've exported and checked a backup and run the migration on a preview first.
- Merging your own PRs once CI and a cross-model review pass, including `app-auth` changes outside sign-in.

When you do need Jaime, ask once: batch your questions, give your recommendation, and keep working on everything that doesn't depend on his answer. This repository's own instructions can add stops that protect other people, but not ones this list already lifts.

## Shared code review rules

These rules draw on [Alibaba Open Code Review](https://github.com/alibaba/open-code-review). Apply them alongside this repository’s own review instructions.

- Review the changed behavior. Read the callers and related configuration, migrations or tests before reporting a defect that depends on them.
- Report a concrete failure you can trace. Point to the changed line, explain what triggers the problem and say who or what it affects.
- Look for missing companion changes across files. Check what happens to existing data, on a retry, and when one step fails if the change affects those paths.
- Prioritize security issues, data loss, broken behavior and material performance problems. Skip style preferences and findings already covered by this repository’s automated checks.

## Web Project Baseline

This repo follows the [Web Project Baseline](https://github.com/jflamb/web-baseline/blob/main/BASELINE.md). List this repo's exceptions outside this section, each with the reason. Where they disagree, the exception wins.

- Open a PR for every change, docs included. Never push to `main`.
- Use the standard commands: `npm run dev`, `npm run dev:seed`, `npm run check`, `npm test`, `npm run test:e2e` and `npm run db:migrate:local`.
- Serve `GET /api/health` and return `{"status":"ok"}` when the site is healthy.
- Build with React, Vite and TypeScript on Cloudflare Workers static assets. Content sites may render plain HTML from the Worker instead.
<!-- repo-minder:shared-review-rules:end -->
