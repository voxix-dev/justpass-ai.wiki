# Decisions

| Area | Decision | Status |
|------|----------|--------|
| Scope | Homework first. Test prep later; each homework stores a test-ready summary (`test_summary` artifact) | decided |
| Users | Worldwide, high school and college | decided |
| Input / output | Text and files (photos, PDF, Word, ...) in. Markdown with KaTeX out, one answer per task | decided |
| Flow | Async, one shot. Accept or send feedback; 48 h review window | decided |
| Runtime | Substrate actors (gVisor), hibernate as soon as the result is saved. Fallback: k8s Jobs + gVisor | decided |
| Code execution | Separate sandbox actor with no network or tokens, reached through an API relay | decided |
| Language | Python 3.14, uv workspaces | decided |
| Web | Vite + React + TypeScript SPA, generated client from OpenAPI | decided |
| Hosting | Web on Firebase Hosting with `/api/**` rewrite; API on Cloud Run; agents on Substrate on GKE; EU region | decided, see cloud note |
| Cloud provider | GCP | on hold: account blocked, may move to AWS or Azure ([note](Architecture#hosting)) |
| Auth | Firebase Auth (email link and anonymous for now; Google later). Bearer ID token, no cookies. Every Jobs API call needs a token; jobs belong to its uid | decided |
| Anonymous accounts | "Continue without an account" signs in anonymously. Signing in with an email link links the credential to that user, so the uid and jobs stay. If the email already has an account, the user signs in to it instead and the guest jobs do not carry over | decided |
| Notifications | In-app polling. Email and push later | decided |
| Models | Opus 5.5 orchestrator, GPT Sol workers, open models for easy steps, all through OpenRouter | decided |
| Harness | Hand-written loop with a plain OpenRouter client, no agent framework | decided |
| Agent memory | Markdown memory docs as Postgres rows, plus agentic search through Context API tools | decided |
| Agents | One agent first, calling OpenRouter directly (`deepseek/deepseek-v4.1-flash`); roles come back step by step, see Agent roles | decided |
| Agent roles | An orchestrator plus workers `general`, `math`, `writer` and the fixed `curator` step, all in the one job actor, no per-role containers, all on one model through `ROLE_MODELS`. Why: same job and student trust boundary, no extra egress. A role gets its own actor only when it needs different egress or must not hold the token, such as a code sandbox or research. Workers also carry OpenRouter web search as an interim step (an accepted risk, [Security](Security#prompt-injection)); a separate `research` role replaces it, then review and tiers | decided |
| Agent permissions | Fixed tools per role; research gets no user data; orchestrator never sees research summaries | enforced for the built roles by `tests/test_roles.py`; research and review are the target ([Security](Security#prompt-injection)) |
| Dispatch | Background task in the API; `POST /run` is answered when the round is done. Unfinished rounds restart at start-up | decided for the fake agent; a real run outlives this, see open questions |
| Reaching Substrate | gRPC to ate-api with a small vendored `ate.proto`; ate-api has no REST API. The API stays outside the cluster, locally too | decided |
| Vector search | pgvector in the same Postgres, added with test prep | later |
| Search API | Tavily or Exa, whichever free tier is better | open |
| Later | Email and push, PDF input, integrations, test prep, subscription, parent accounts, full GDPR/COPPA | later |

## Settled

- On Cloud Run the API reaches ate-api with Google ID tokens (audience `api.ate-system.svc`) that it fetches from
  the metadata server, through an extra `google` JWT provider in ate-api's `ate-api-authentication` config, which
  ate-setup keeps. Its access policy member is `user:<numeric id of the API's service account>`. A Kubernetes
  service account token can't be made permanent: ate-api rejects a token without `exp`, so it would need a
  scheduled refresh. Locally (kind, floci) the API still reads a Kubernetes token for `homework/api` from a file.
- The router has no JWT support and always requires mTLS, so the API gets a client certificate from our
  own CA (Terraform `tls`), which the router trusts.
- ate-api and the router are exposed through internal load balancers, reached from Cloud Run by direct
  VPC egress. Cloud Run runs min 1 instance with CPU always allocated, so the dispatcher keeps running.
- Substrate is installed by its `ate-setup` CLI from a v1.0.0 checkout in the deploy workflow, not by
  Terraform's Kubernetes provider: upstream ships no Helm chart or manifests.
- The API reads the actor template's name from a file (`ATE_TEMPLATE_FILE`): Cloud Run reads a
  secret mounted as a file at its latest version on every read, but fixes a secret environment variable when an
  instance starts, so a new template would not reach running instances.
- Worker pods carry `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"`: draining a node would crash the
  actor on it. A node with a worker is released only when its workers move, so the pool may stay above one node
  for a while after a scale-up.
- The cluster is on the REGULAR release channel with a maintenance exclusion that blocks minor and node upgrades
  until the version's end of support. Upstream wants worker nodes never auto-upgraded (an upgrade drains a worker),
  and GKE no longer lets new clusters go without a channel; the exclusion is its documented replacement. Node
  upgrades are done by hand.
- Terraform deploys the API image together with its environment, in one Cloud Run revision. With CI deploying
  the image after the apply, a commit that changes the environment started the new environment on the old image,
  which crashed; deploying the image first fails the same way the other way round.

## Open questions

- How the agents are deployed. Substrate has only one Kubernetes resource here, the worker pool, which
  is a kustomize base (`kubectl apply -k`, GitOps later). The atespace, its access policy and the
  actor template live in ate-api, which has no declarative path, so `deploy/substrate/agents.yaml`
  describes them and `python -m api.substrate_sync` makes ate-api match it, as Substrate's own
  `ate-setup` does. Templates are immutable: each one is named after its content. A test keeps the
  template's limits inside the worker's. In production the deploy workflow's `cluster` job runs the sync with a short-lived token for
  `ate-client`, the bootstrap owner (`--authz-bootstrap-owners`).
- `POST /run` has no overall time limit, because a real agent takes as long as it takes. The agent
  writes a newline every 5 s while it works, and the API gives up after 60 s without a byte
  (`IDLE_TIMEOUT`), which also covers waking a suspended actor. The connection stays open for the
  whole run, so an API restart loses the connection and the round is claimed again once its lease
  runs out, and the new claim starts a run of its own on the agent (its lease differs). Reporting
  the result through the Context API would let the agent finish without a connection.
- Nothing limits how many actors run at once; a job waits up to 60 s for a free worker, then fails.
  Add a limit with the spend limits.
- Actors are not swept. A clean-up that fails three times leaves a running actor holding a worker
  until someone deletes it, and actors of `expired` jobs are never deleted, because there is no
  expiry sweeper yet. A sweep needs `ListActors` compared with job status.
- The `run_code` relay in the Context API is not built yet.
- Actors on kind reach the Context API, and only it, through an egress policy for the Service
  `context-api`, whose endpoint is an nginx relay that passes only POST `/v1/context/` to the API on
  the host over a unix socket (see Local development). The API checks each actor's policy every round
  and replaces it when `CONTEXT_API_URL` has changed, and refuses at start-up a host Substrate would
  refuse in a rule (an IP address, a trailing dot). Production has no relay: the policy would be a
  `tls_passthrough` rule for the API's public host on 443 (SNI only; the Context API checks its own
  token), or an `http` rule where the gateway terminates TLS. Not built yet, because the one real
  agent does not exist. The API and Postgres never run on the cluster.
- The Jobs API answers in the web app's shape: `queued`/`running`/`done`/`failed` plus `accepted`,
  mapped from the job's status (`done` covers `awaiting_review`, `accepted` and `expired`). Feedback
  adds a round to the same job. Still missing: asking for `subject`/`level`/`language` (fixed defaults for now).

- Currency in answers: `$5 and $10` is parsed as math, because answers use `$...$`. The writer has to
  escape it as `\$`, or answers move to `\(...\)`. Decide with the real writer prompt.
- Retried submissions: if a response is lost after the commit, sending again makes a second job or
  round. It needs an idempotency key before paid solvers run.
- `result` has no length or depth limit. Add one with the real solver: a large answer can freeze the tab.
- `GET /jobs` stops at 100 jobs with no pagination; the web app says so.
- `/docs` and `/openapi.json` are public and the API sets no security headers. Settle this with the
  deploy config.

## Risks

| Risk | Mitigation |
|------|------------|
| Substrate is pre-1.0 | Postgres is the source of truth, so falling back to k8s Jobs changes only the dispatcher |
| Model spend runs out | Key credit limit, daily dispatch stop, recorded responses in tests |
| School Google accounts block third-party sign-in | Anonymous and email-link sign-in |
| Reasoning lost between tool calls on OpenRouter | Pass `reasoning_details` back unchanged; covered by tests |
