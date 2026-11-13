# Architecture

```
web (SPA) ──/api/** + Firebase ID token──▶ API (FastAPI) ──▶ Postgres, object storage
                                            │      ▲
                              start/resume  │      │ Context API (per-round token)
                                            ▼      │
                                  agent actor (Substrate, gVisor) ──egress gateway──▶ OpenRouter, search API
                                            │
                                  run_code via the API ──▶ sandbox actor (no network)
```

## Components

**Web app** (`apps/web`). Vite + React + TypeScript single-page app. Mobile-first: take a photo,
submit, come back later. Polls the API for finished jobs (TanStack Query `refetchInterval`) and
renders results as Markdown with KaTeX. Its API client is generated from `contracts/openapi.json`;
that file is the only interface between frontend and backend.

**API** (`apps/api`). One FastAPI app with three parts:
- *Jobs API*: submit, list, poll (`updated_since`), get, accept, feedback. Students see only their
  own jobs. It answers at once; the agent works in the background and the web app polls.
- *Dispatcher*: runs each round on the job's agent actor, saves the answer, and suspends or deletes
  the actor (see [Job lifecycle](Job-lifecycle#how-a-round-runs)).
- *Context API*: the tools agents call, as `POST /v1/context/<tool>` (`get_task`, `read_artifact`,
  `write_artifact`, `get_profile`, `get_subject_memory`, `update_memory`, `list_history`,
  `search_history`). It is not in `contracts/openapi.json`: only agents call it. One agent has all
  the tools; there are no roles. `run_code` is not built.

It also enforces the spend limits. Postgres is the source of truth; a Substrate snapshot only makes
resuming faster.

**Agent actor** (`apps/agent`). One Substrate actor (gVisor sandbox) per job. It serves `/readyz`
and `POST /run`, whose body and reply are `AgentRun` and `AgentAnswer` in `packages/shared`. With an
OpenRouter key (sent by the API with each round) it calls the model with sympy math tools on the task text alone (no Context API, no documents, and feedback rounds get the fixed sample answer); without one it
waits 10 seconds and returns a fixed sample answer, and a
task with the whole word "fail" gets no answer. With a Context API to reach, the fixed-answer path reads the task and
profile and writes a draft through it, and shows the student's feedback in its answer. `AgentRun`
and its `context` grant forbid unknown fields, so the API and agent images deploy together. See [Agents](Agents).

**Sandbox actor**. Runs model-written code for the solver role. A separate actor with no
EgressPolicy (so no network) and no tokens or user data. An actor can't call another actor
directly, so `run_code` goes agent → Context API → sandbox actor.

## How they communicate

| From → to | Transport | Auth |
|-----------|-----------|------|
| Web → API | HTTPS, same origin under `/api/**` (no CORS) | Firebase ID token in `Authorization: Bearer`, no cookies |
| API → ate-api (create, suspend, delete actors) | gRPC, TLS | Bearer token; an access policy makes its identity editor of the `justpass-agents` atespace. Locally a service account token, on Cloud Run a Google identity token |
| API → agent actor | Substrate atenet router | mTLS, the API's SPIFFE ID must be on the router allowlist |
| Agent → Context API | HTTPS | HMAC-signed token for one round of one job (2 h) |
| Agent → OpenRouter / search | Substrate egress policy (openrouter.ai:443, TLS passthrough) | The API sends the key with each round; the actor holds it for that round |
| API → sandbox actor | Substrate atenet router | mTLS, same as above |

The API verifies Firebase ID tokens itself (PyJWT against Google's signing keys), see
`apps/api/src/api/auth/firebase.py`. The API serves the same routes with and without the `/api`
prefix, because Firebase Hosting forwards it.

## Hosting

- **Web**: Firebase Hosting (static files on a CDN) with a `/api/**` rewrite to the API, so both
  share one HTTPS domain. Rewrite limits: 60 s per request, all cookies except `__session` are
  stripped. Every PR can get a preview URL.
- **API**: Cloud Run (serverless). Not on the Substrate cluster: Substrate changes the control plane,
  and a cluster for the API alone is overkill.
- **Agents**: Substrate on GKE, one zonal cluster, node pool scaled to zero when idle. Substrate is
  the only thing on the cluster: the API and Postgres never run there, locally included. Without
  Substrate (compose, CI, a laptop), `AGENT_URL` sends every job to one plain agent server instead,
  which has nothing to suspend or delete.
- **Data**: Cloud SQL Postgres (databases `app` and `substrate` on one instance), Cloud Storage
  buckets `app-data` and `snapshots`.
- **Region**: EU.
- **Local**: everything runs on a laptop (Postgres in compose, Firebase Auth Emulator, Substrate on
  kind). See [Local development](Local-development).

> **Note: cloud provider.** Access to the GCP account is currently blocked by Google's account
> review. The target cloud may change to AWS or Azure soon. Terraform for the API (Cloud Run) and
> Postgres (Cloud SQL) exists in `deploy/terraform` (module, `prod` and `local` roots), but the GCP
> project is not live yet, so the deploy job is gated on repository variables. GKE and Substrate
> infrastructure is still to come; development runs locally.

### API on Cloud Run

- Public invoker: the API verifies Firebase tokens itself.
- Min 1 instance with CPU always allocated, because the dispatcher sweeps in the background.
- Cloud SQL through the unix socket volume; secrets from Secret Manager. Cloud SQL accepts encrypted
  connections only.
- Terraform ignores the image, so CI owns it (see [CI](CI#deploy)).
- Terraform state lives in a GCS bucket made by hand. It holds the secrets, so it has versioning,
  uniform bucket-level access and read access for admins only.
