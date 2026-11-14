# Security

Treat every homework photo, PDF and web page as untrusted input: it can contain instructions aimed
at the agent.

## Prompt injection

An injection becomes dangerous when one agent has all three of: private data, untrusted content,
and a way to send data out (web fetch counts, since a URL can carry data). The target design gives
no role all three.

> **How the agent keeps this rule today.** The agent has a model and two roles, `general` and `curator`, in one actor
> per job, and both reach private data (the profile and memory docs) through the Context API. The only untrusted
> content they read is the student's own task and feedback, and the Context API shows them only that student's data,
> so an injection can reach nothing the student could not see anyway. They have no way out: the actor's egress
> policy allows only the Context API (on kind, through a relay that passes only its paths) and `openrouter.ai` for the
> model, the agent sends the model only fixed request settings, and no tool fetches a URL or runs code. Roles are kept
> apart by fixed tool lists in the agent, not by separate actors. A role that needs other egress or must not hold the
> Context API token, such as running code or web research, gets its own actor and egress policy, reached through a
> Context API tool, so no single actor has all three.

## What each role can touch

The target design, for when roles return.

| Role | Private data | Untrusted content | Way out | Tools |
|------|--------------|-------------------|---------|-------|
| research | none | web pages | search, fetch | `web_search`, `web_fetch`, `write_artifact` |
| writer | style profile | research notes | none | `read_artifact`, `get_profile`, `write_artifact` |
| solver | task only | homework photo | none | `run_code`, `write_artifact` |
| review | task only | the draft | none | `read_artifact` |
| orchestrator | profile, history | artifact ids and statuses | none | `run_agent`, `get_profile`, `get_subject_memory`, `list_history`, `search_history` |
| curator | profile, memory | feedback text | none | `get_profile`, `get_subject_memory`, `update_memory` |

- **Fixed tools per role.** A tool missing from the list doesn't exist for that agent.
- **Strict research brief.** `{topic, questions[], level, language, length}`, with length caps. No
  free-text field where personal details could leak into search queries.
- **Research results stay out of the orchestrator.** It sees artifact ids and statuses, not the
  summaries written after reading web pages.
- **Notes are untrusted.** The writer's prompt wraps research notes as source material, not
  instructions. The reviewer flags content that doesn't belong (links, odd instructions).
- **Code runs in its own actor**: no network, no token, no user data. The job is the trust boundary:
  one run can affect later runs of the same job, never another job.

Worst case for a successful injection: a bad answer that the reviewer and the student both see. It
can't leak this student's data or anyone else's.

## Answers are untrusted

An answer is model output that has read homework photos and web pages, and a URL counts as a way
out: an image that loads by itself could carry a student's data to any server. So the web app:

- Never loads images from an answer. Their alt text is shown instead, and a CSP (`img-src 'self'
  data:`) backs this up. Keep this: the writer holds `get_profile` and writes the final answer.
- Shows the destination host beside every link, and opens links in a new tab without a referrer.
- Keeps KaTeX `trust` off and limits size and macro expansion, so a formula can't take over the page.
- Shows an answer that can't be rendered as raw text, with the review actions still there.

Feedback is shown as plain text, never pasted into the answer's Markdown.

## Tokens and secrets

- Context API tokens are HMAC-SHA256 signed (`CONTEXT_TOKEN_SECRET`, at least 32 characters; the API
  refuses to start with a `CONTEXT_API_URL` and no valid secret). One token covers one round of one
  job and lasts 2 h; the dispatcher mints a fresh one per claim. It travels in `AgentRun.context`,
  stays in the harness, and never appears in a prompt. Every query is filtered by the token's job
  and user, and writes are refused with 409 unless the job is `processing` and the token's round is
  the newest.
- The API reaches Substrate with a short-lived token and client certificate, and its access policy
  covers the `justpass-agents` atespace only. Locally `deploy/local/identity.sh` writes both to a
  git-ignored folder; they last 24 hours.
- The OpenRouter key is not added at the egress gateway (Substrate egress rules cannot do that). The API sends it with each round, and the actor keeps it in memory only. Egress allows openrouter.ai:443 as TLS passthrough when a key is set.
- CI authenticates to the cloud with workload identity federation, no JSON key files. Gitleaks runs on every PR.
- Firebase Auth Emulator mode skips signature checks, so it only starts with a `demo-*` project ID.

## User data

- Users are mostly minors. Host in the EU. The agent routes to the cheapest provider without a ZDR filter, so a provider may retain prompts; `zdr=true` is the switch if that changes.
- Every row and storage path carries `user_id`, so deleting a user is one query plus one folder.
- A "16+ or parental consent" checkbox and `consent_at` for now. Full GDPR/COPPA compliance before
  any paying users.
