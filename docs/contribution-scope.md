# Contribution Scope

Rally / Activity Matching Platform is kept in this portfolio as a full-stack reference project, not as a primary resume project. It is useful for discussing product modeling, database-backed workflows, compatibility scoring, and tests, but it should not be presented as solo work.

## Safe Interview Discussion Areas

- Activity-first product model: activities, join requests, ratings, notifications, and public profiles.
- Compatibility scoring tradeoffs: interests, proximity, rating, and completed-activity history.
- Prisma/PostgreSQL schema modeling and API route boundaries.
- Unit-test coverage around scoring, join requests, ratings, profile stats, and route behavior.
- E2E smoke coverage for the home flow and the remaining gaps around authenticated multi-user flows.

## Boundaries

- Keep teammate ownership explicit when discussing product, UI, or implementation choices.
- Do not describe the fork as a production social network; it is a course/project portfolio app.
- The removed `.claude`, `.mcp.json`, `session-log.txt`, and `session-logs/` files were local development artifacts, not product code or public documentation.

## Follow-Up Validation

Before pinning this ahead of the resume-aligned repos, rerun:

```bash
npm test
npm run lint
npm run build
npm run test:e2e
```

Record any environment variables, database setup, or Playwright caveats in this file instead of committing local session logs.
