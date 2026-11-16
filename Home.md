# JustPass wiki

Design docs for [justpass-ai](https://github.com/voxix-dev/justpass-ai). When a PR changes a design
decision, update the page that records it.

| Page | Covers |
|------|--------|
| [Architecture](Architecture) | Components, how they communicate, hosting |
| [Job lifecycle](Job-lifecycle) | Job states, rounds, review window, hibernation |
| [Agents](Agents) | Orchestrator and workers, tiers and models, playbooks, OpenRouter |
| [Security](Security) | Role permissions, prompt injection, secrets, user data |
| [Data](Data) | Postgres tables, object storage, agent memory, vector search later |
| [Local development](Local-development) | Postgres, Firebase Auth Emulator, Substrate on kind |
| [CI](CI) | Checks that run on every PR, evals |
| [Runbook](Runbook) | Finding what is broken in production, rollback, disaster recovery |
| [Decisions](Decisions) | Decision log and open questions |

Scope today is homework: text, photos or files in, Markdown with KaTeX out. Test prep comes later; the data
model already stores what it will need.
