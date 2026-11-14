# Agents

> The orchestrator and worker design below is the target and is not built yet. For now there is one agent that holds all tools, with no roles (orchestrator, research, writer, curator, workers). Roles come later if there is time. Today that agent runs `deepseek/deepseek-v4.1-flash` on OpenRouter (cheapest provider) with sympy math tools and a document tool.

**Today there is one agent.** It runs in a Substrate actor, one actor per job. It calls OpenRouter directly with `deepseek/deepseek-v4.1-flash` (`provider.sort=price`, so the cheapest provider). With a Context API to reach, it reads the task, the student's profile and the feedback with `get_task` and `get_profile`, and the model has sympy math tools and `write_document`, which saves a draft with `write_artifact`. The model's text reply is the answer. The agent keeps each job's conversation in memory, one copy per answered round (the newest 64 jobs), so a feedback round continues the newest earlier round with the new feedback, and a round that runs again under a new lease does not see its own first attempt; the actor's memory snapshot keeps the process between rounds. A process that has lost it rebuilds the job from the task and all feedback so far, without the earlier answers. A run that a newer round or lease has overtaken does not replace the conversation. The actor log says which way each round went (`continues round N` or `starts from the task`). The API reads `OPENROUTER_API_KEY` from its env and sends it with each round. Without a key it waits 10 seconds and returns a fixed sample answer. With a Context API to reach, that fixed-answer path also calls `get_task`, `get_profile` and `write_artifact` (a draft; `get_task` lists the rounds by their row numbers, which can have gaps, see [Job lifecycle](Job-lifecycle)), and its answer repeats the student's feedback in fenced code blocks, so student text never renders as Markdown. This proves the path from the
API through Substrate and back before anything real depends on it.

The plan is to go from here in steps: make the one agent real and let it do everything, and only
when that works, split it into roles. Roles were removed from the code for now (`roles.py`,
playbooks, tiers, `artifacts.role`), because building on them from the start would make development
harder. Everything below this line is the target design, not the current code.

---

An orchestrator plans and delegates; workers do the work. The orchestrator uses a strong model so
the plan comes out right, but it only writes briefs and reads short results. Full content never
passes through its context: workers write to the artifact store and return an id.

## The orchestrator's one tool

```
run_agent(role, tier, instructions, input_artifacts[])
  → {artifact_id, summary, status, confidence}
```

- Roles and tiers are limited to the steps of the chosen playbook.
- Inputs must be artifacts of this job (the request's inputs or something a worker wrote).
- Research summaries never reach the orchestrator; it gets the artifact id and status only.
- The final artifact must pass review. A failed review reruns the step one tier higher, at most twice.
- Spend and turn limits end the job with a failed result instead of overshooting.

## Roles

| Role | Does | Default tier |
|------|------|--------------|
| orchestrator | Picks a playbook, writes briefs, decides retries | Opus |
| research | Web search and reading; gets no user data | mid |
| writer | Writes essays and answers | mid, strong if hard |
| solver | Solves tasks, can run code in the sandbox | mid |
| review | Checks the result against the task | mid |
| curator | Updates memory docs after accepted runs or feedback | cheap |

Tool lists per role: [Security](Security#what-each-role-can-touch).

## Tiers and models

Workers ask for a tier, never a model name. One config maps `(role, tier)` to models, so trying a
new model is a config change.

| Tier | Model | Used for |
|------|-------|----------|
| orchestrator | Opus 5.5, low–medium effort | Planning and delegation only |
| strong | Opus 5.5, Fable 5.1 when needed | Hard essays, proofs, the last retry |
| mid | GPT Sol | Default worker: research, writing, solving, review |
| cheap | Open models | Reading the photo, splitting tasks, formatting |

## Playbooks

YAML files in `apps/agent/src/agent/playbooks/`, validated against a schema. The orchestrator picks
one and fills it in; it plans from scratch only when none fits.

- `essay`: research → write → review
- `math`: one solver per task in parallel → verify with code → format

## OpenRouter

All model calls go through OpenRouter with a plain HTTP client (no agent framework):
- Pass `reasoning_details` back unchanged across tool calls.
- Prompt caching on, one `session_id` per job so the cache stays warm.
- The agent routes to the cheapest provider (`provider.sort=price`) without a ZDR filter, so a provider may retain prompts. `zdr=true` is the switch if that changes.
- Retry 429, 5xx and timeouts with backoff, under a per-call timeout.
- Subagents are our own `run_agent` tool, not `openrouter:subagent`, which can't reach our storage
  or sandbox.

## Spend limits

- Credit limit on the OpenRouter key ($20).
- The API stops dispatching when the day's spend reaches $1.
- 3 jobs per user per day.
- Tests replay recorded responses; pipeline tests use free models with fake data. `AGENT_FAKES=1`
  runs a scripted job with no model calls.
