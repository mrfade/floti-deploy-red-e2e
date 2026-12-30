# floti-deploy-red-e2e

Test fixture for Floti's live end-to-end tests of MAI-1077. Not a real product, holds no real data, and no workflow
deploys anything: they only echo, or fail on purpose when the state file under `deploy/` says `fail`.

- `CI`: always green.
- `Deploy staging` (push to `main`) and `Deploy production` (started by hand) declare the environments `staging` and
  `production` and follow `deploy/<env>.state`.
- `Deploy demo` only names an address; `Deploy preview` has two jobs. Both are there for Floti to ask about.
