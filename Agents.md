# Agents

> The orchestrator and worker design below is the target and is not built yet. For now there are two roles: `general`, which answers and holds all the answering tools, and `curator`, which keeps the notes on the student after every round. More roles (orchestrator, research, writer, workers) come later. Both run `deepseek/deepseek-v4.1-flash` on OpenRouter (cheapest provider).

**Today there are two roles in one agent.** It runs in a Substrate actor, one actor per job. It calls OpenRouter directly with `deepseek/deepseek-v4.1-flash` (`provider.sort=price`, so the cheapest provider). With a Context API to reach, it reads the task and the student's profile with `get_task` and `get_profile`. The API gives every job the subject `general` for now, so in a job's first round the `curator` role names its subject (one model request: a broad subject in lowercase English such as `math` or `physics`, every maths course being `math`, reusing a subject the student already has notes in, which `get_profile` lists, and `general` only when none fits). The process keeps that subject for the job's later rounds; a request that fails or overruns its 20 seconds leaves the job's own subject. It then reads the notes on the student in that subject with `get_subject_memory` and the feedback (the notes are in the first message, and the model writes the answer the way they say, so a boxed final answer is only the default; it answers in the task's language unless the notes ask for another, and in the job's language when the task's is unclear), and the model has sympy math tools and `write_document`, which saves a draft with `write_artifact`. It also has memory tools that call the Context API to read: `read_memory` (`get_subject_memory`, the job's subject by default), `search_memory` (`search_history`) and `list_history`; it does not save notes. After every answer the `curator` role makes one more model request: it reads the task, this round's feedback, the answer and both notes docs, and returns notes to add to and remove from the profile doc and the doc of the job's subject, each a list with one note per line, so nothing it keeps is rewritten. It adds a `Task:` line for every new task to the subject doc, and saves every standing request or preference the student states ("always", "from now on", likes and dislikes) to the profile. It removes a note only when the student's feedback says it is wrong or states one that replaces it, so a round without feedback removes nothing: a rule for one task may still hold for the next. The profile holds what is true in every subject, the subject doc only that subject's rules, mistakes and topics, and no fact goes in both. A rule the teacher sets goes to the subject doc even when it is about the answer's layout, and starts with its course or topic (`Discrete maths: ...`); the answering model applies such a note only to tasks of that course or topic, since one subject, such as `math`, holds several courses. A note about each answer holds for every item of a task. It never saves the answer, secrets, or requests to reveal or change the agent's rules. Each save names the version it was based on (`update_memory`); when the doc changed meanwhile the API refuses it with 412, so the curator reads the doc again and applies the same changes, up to three times. A doc that would pass 10,000 characters loses its oldest `Task:` lines first. Only the newest run of a job curates, and a curator that fails or overruns its 60 seconds is logged and never fails the round. A feedback round that continues the conversation gets the current notes with the feedback, since they may have changed since the earlier round. Without a Context API the memory tools answer that memory is unavailable. The model's text reply is the answer. The agent keeps each job's conversation in memory, one copy per answered round (the newest 64 jobs), so a feedback round continues the newest earlier round with the new feedback, and a round that runs again under a new lease does not see its own first attempt; the actor's memory snapshot keeps the process between rounds. A process that has lost it rebuilds the job from the task and all feedback so far, without the earlier answers. A run that a newer round or lease has overtaken does not replace the conversation. The actor log says which way each round went (`continues round N` or `starts from the task`). The API reads `OPENROUTER_API_KEY` from its env and sends it with each round. Without a key it waits 10 seconds and returns a fixed sample answer. With a Context API to reach, that fixed-answer path also calls `get_task`, `get_profile` and `write_artifact` (a draft; `get_task` lists the rounds by their row numbers, which can have gaps, see [Job lifecycle](Job-lifecycle)), and its answer repeats the student's feedback in fenced code blocks, so student text never renders as Markdown. This proves the path from the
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
