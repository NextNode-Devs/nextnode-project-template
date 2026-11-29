# Project repository (created by NextNode)

This repository was created by **NextNode** for a client project. The client
owns it; the NextNode team works in it.

## How work gets in

1. Make a branch from `main` (for example `feature/booking-flow`).
2. Push it and open a pull request into `main`.
3. CI runs on every pull request. It must pass, and one reviewer must approve.
4. The Team Lead (or the repository admin) merges.

`main` is protected: nobody pushes to it directly. Changes to `.github/`
(workflows, CODEOWNERS) need the repository admin's review.

## Continuous integration

`.github/workflows/ci.yml` runs whatever the project has:

- a `package.json`: `npm ci`, then `npm run lint`, `npm test` and `npm run build` when they exist
- a `pyproject.toml` or `requirements.txt`: install, then `pytest` when there are tests

Replace or extend it as the project grows; keep the job named `ci`, because
branch protection requires it.

## Deployment secrets

Deployment keys (hosting, cloud) belong to the client's own accounts. Keep
them in a protected GitHub **environment** (Settings → Environments) that only
runs on `main` and needs a reviewer, never in the code.
