# Local development

## Python services

```
uv sync
cp .env.example .env
docker compose up -d --wait db
uv run --env-file .env alembic upgrade head
uv run --env-file .env pytest
uv run --env-file .env uvicorn agent.server:app --port 8001 &   # the fake agent, AGENT_URL in .env
uv run --env-file .env uvicorn api.main:app --reload            # http://localhost:8000
```

Or run the API and one agent in containers next to the database: `podman compose up -d --build api`
(also on `localhost:8000`; it applies the migrations on start). Docker works the same.
`AGENT_SOLVE_SECONDS` sets how long the fake agent waits, 10 by default.

Ports taken? `API_PORT` moves the API for compose and `pnpm dev`. `DB_PORT` moves Postgres; change the
port in `.env` too. `/health` says the process is up; `/ready` also checks the database, and is what
the compose healthcheck uses.

Tests create and drop their own database on `TEST_DATABASE_URL`. Without the env file the database
tests are skipped.

## Web app

See [apps/web/README.md](https://github.com/voxix-dev/justpass-ai/blob/main/apps/web/README.md). `pnpm dev` serves on `localhost:5173` and proxies
`/api/**` to the API on `localhost:8000`. `pnpm e2e` runs the Playwright tests against that API (CI runs them
against the compose `api` service). They need `AGENT_SOLVE_SECONDS=0`, and they are timing sensitive: don't
build images at the same time.

## Auth

Use the Firebase Auth Emulator for local accounts:

```
firebase emulators:start --only auth --project demo-justpass
```

In `.env`: `FIREBASE_PROJECT_ID=demo-justpass`, `FIREBASE_AUTH_EMULATOR_HOST=localhost:9099`. The API
refuses emulator mode with a non-`demo-*` project ID.

## Substrate on kind

Agents run as Substrate actors on a local kind cluster (rootless podman works).

```
source deploy/kind/env.sh
```

- `env.sh` sets `KUBECONFIG=~/.kube/substrate-kind.yaml` (never `~/.kube/config`) and
  `ATE_INGRESS_ALLOWED_SPIFFE_IDS`, the clients the atenet router accepts.
- Machine-specific settings (container runtime, Go location) go in `deploy/kind/env.local.sh`,
  which is not committed.
- Build the cluster with Substrate's quickstart (`hack/create-kind-cluster.sh` in the Substrate
  repo). Images go to the local registry at `localhost:5001`.
- Only Substrate and the agents run on the cluster. The API and Postgres run in podman next to it,
  as production has them on Cloud Run and Cloud SQL.
- `deploy/kind/deploy.sh` builds the agent image, sets up the worker pool and template, and starts
  the API with `compose.yaml` plus `deploy/kind/compose.yaml`. Run it again after a change: each
  agent image gets a new template, because templates are immutable. Set `CONTAINER_TOOL=podman` in
  `env.local.sh` with rootless podman. `kubectl ate` must be on `PATH` (`~/go/bin`).
- `deploy/kind/identity.sh` gives the API the identity `homework/api` with no pod: a service account
  token for ate-api, and a client certificate for the router from a PodCertificateRequest. They last
  **24 hours**; rerun it after that, and the API picks them up without a restart. The files, with a
  private key, stay in the git-ignored `deploy/kind/.identity/`.
- `deploy/kind/forward.sh` keeps port-forwards to ate-api (8443) and the router (9443) up, on
  `127.0.0.1` only. `deploy.sh` starts it. The API uses the host network to reach them, and binds to
  `127.0.0.1` itself, so nothing reaches the LAN.
- `deploy/kind/e2e.sh` sends jobs through the API and checks each job's actor: 10 s to the answer,
  suspended, feedback wakes it, accepted deletes it, and four jobs at once on two workers.
- The router only accepts mTLS. `deploy/kind/router-client.yaml` runs a debug pod with the API's
  identity (`spiffe://cluster.local/ns/homework/sa/api`); its header shows the curl to call an actor.
- Actor commands: `kubectl ate create actor ...`, `kubectl ate suspend actor ... --mode=sync`; the
  next request resumes it.
- On Linux, if Envoy crashes on inotify, raise `fs.inotify.max_user_instances=1024` and
  `fs.inotify.max_user_watches=524288`.
- After a host reboot, start the registry, the kind node and the buildx builder containers again.
  Pods get new IPs but workers keep the ones they registered, so every request to an actor fails
  with a 503 and `UF,URX` in the router's Envoy log. Recreate the workers:
  `kubectl -n justpass-agents delete pod -l ate.dev/worker-pool=agent`.
