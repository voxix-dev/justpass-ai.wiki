# CI

GitHub Actions, `.github/workflows/ci.yml`. Pre-commit hooks run ruff and `uv lock --check` locally;
run the rest with the commands in [AGENTS.md](https://github.com/voxix-dev/justpass-ai/blob/main/AGENTS.md#before-you-push).

| Check | Tool | Catches |
|-------|------|---------|
| Format, lint | ruff | Messy code |
| Types | pyright | Made-up fields, wrong signatures |
| Module boundaries | import-linter | `api` and `agent` importing each other |
| Dependencies | deptry, `uv sync --locked` | Unused, missing or unlocked packages |
| Tests | pytest against Postgres 18 | Regressions |
| Coverage of changed lines | diff-cover, 70% | Untested additions |
| API contract | `api.export_openapi` must leave `contracts/` unchanged | Forgotten contract updates |
| Protobuf | grpcio-tools regen must leave `ate_pb2.py(i)` unchanged; buf lint and format | Stale stubs, messy `ate.proto` |
| Substrate API subset | `test_ate_proto.py` against upstream `ateapi.proto` at a pinned commit | Wrong field number, type or oneof |
| Web | oxlint, tsc, vite build, generated client matches contract | Frontend breakage, client drift |
| End to end | Playwright (Chromium) against the compose `api` and `agent` services and Postgres | Web and API out of step |
| Secrets | gitleaks | Keys in code or history |

Changes reach `main` through PRs with green checks. One PR is one small feature or fix, based on
`main`; no stacked PRs. A PR that depends on another waits until that one is merged. Rules:
[AGENTS.md](https://github.com/voxix-dev/justpass-ai/blob/main/AGENTS.md#pull-requests).

## Images

Once the checks pass on `main`, the `images` job publishes `ghcr.io/voxix-dev/justpass-ai/api` and
`ghcr.io/voxix-dev/justpass-ai/agent`, each tagged with the commit SHA. An ActorTemplate needs the
agent image pinned by digest: use the digest of the SHA tag (`crane digest <image>:<sha>`). Substrate
pulls anonymously, so the `agent` package must be public. GHCR makes a new package private, and a
workflow can't change that: an org owner sets it once in the package settings. Production runs the ghcr API
image too, so the `api` package must be public as well, see [Deploy](#deploy).

## Deploy

`.github/workflows/deploy.yml` runs after `ci` succeeds on a push to `main`, and only when the repository
variable `GCP_PROJECT_ID` is set (the GCP project is not live yet). It skips if `main` has moved on, so a late
older run cannot roll back a newer deploy. It authenticates with Workload Identity Federation, restricted to
this repository and owner IDs, the `main` branch and the deploy workflow. It builds nothing: it resolves the
digest of the API image the `images` job pushed for that commit and updates the Cloud Run image to it through the
v2 REST API (`deploy/gcp/deploy-api.sh`). Cloud Run cannot pull from GHCR, so it pulls through an Artifact Registry
remote repository that proxies `ghcr.io` anonymously. Terraform ignores the image, so CI owns it. Then the `web`
job builds the web app and deploys it to Firebase Hosting (`apps/web/firebase.json`, `/api/**` rewritten to the
Cloud Run service). Terraform (`deploy/terraform/prod`) also sets up Firebase in the same project: Auth through
Identity Platform, the web app and the Hosting site.

Two more CI jobs cover the infrastructure: `terraform` (fmt, validate, `terraform test` of the module) and
`gcp-e2e` (the module and the deploy script against floci-gcp, see
[Local development](Local-development#testing-the-gcp-setup-locally)).

## Evals

Real homework samples with what a good answer must contain (`evals/`). They cost model credits, so
they run nightly or on PRs labelled `run-evals`, never on every PR. Synthetic samples aren't useful;
the set needs real, anonymized homework photos.
