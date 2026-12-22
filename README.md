# floti-deploy-red-e2e

Test fixture for Floti's live end-to-end test of MAI-1077 ("the repository's own deploy workflow stays red").
Not a real product and holds no real data. The deploy workflows deploy nothing: each one reads its state file under
`deploy/` and ends green (`ok`), red (`fail`), or waits five minutes before failing (`slow`, used to cancel a run).

- `CI` (`.github/workflows/ci.yml`): always green, a CI workflow for contrast.
- `Deploy production` (`.github/workflows/deploy-production.yml`): follows `deploy/production.state`.
- `Deploy staging` (`.github/workflows/deploy-staging.yml`): follows `deploy/staging.state`.
