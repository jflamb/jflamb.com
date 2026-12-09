<!-- repo-minder:shared-review-rules:start -->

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
