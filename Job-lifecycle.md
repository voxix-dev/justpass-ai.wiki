# Job lifecycle

The flow is async and one-shot: the student submits, leaves, and is notified in the app when the
result is ready. They accept it or send feedback. Feedback starts a new round of the same job.

```
received ──dispatch──▶ processing ──result saved──▶ awaiting_review ──accept──▶ accepted
                          │   ▲                        │      │
              error after │   └──── feedback ──────────┘      │ 48 h, no reply
                  1 retry ▼                                    ▼
                        failed                              expired ──feedback──▶ processing
```

| State | Agent actor | Notes |
|-------|-------------|-------|
| `received` | none | Upload saved, job row written |
| `processing` | running | One round is in progress |
| `awaiting_review` | hibernated | Snapshot kept until the review deadline |
| `accepted` | gone | Final; snapshot deleted |
| `expired` | gone | Result kept, snapshot deleted. Late feedback starts a fresh actor. No sweeper sets this state yet |
| `failed` | gone | Final, after one retry in round 1. A later round that fails returns to the last answer. The student is notified |

Accept and feedback carry the round the student saw, and the API answers 409 if a newer one exists,
so a stale tab can't accept an answer it never showed.

Transitions are defined once in `shared.models.TRANSITIONS`; the API refuses anything else. Load the
job with `SELECT ... FOR UPDATE` before changing its status, so two requests (for example feedback
and the expiry sweeper) can't both win.

## How a round runs

`POST /jobs` and feedback commit the job and answer at once, with status `queued` or `running`. The
dispatcher then works in the background:

1. Move the job to `processing`.
2. Create the actor `job-<id>` from the template, unless an earlier round already did.
3. `POST /run` through the router, which wakes a suspended actor. An actor fills its worker, so
   when all workers are taken the router answers 503 and the job waits for one, up to 60 s. The
   reply streams a newline every 5 s until the answer; 60 s without a byte is an error. Errors
   other than the 503 get one retry.
4. Suspend the actor, or delete it if there is no answer: a crashed actor can't be resumed, so the
   next try needs a fresh one.
5. Save the result. An answer moves the job to `awaiting_review`. No answer in round 1 moves it to
   `failed`. No answer to feedback drops that round and moves the job back to `awaiting_review` on
   the last answer: `failed` is final, and a failed revision must not cost the student the answer
   they have. The web app sees the job come back on the old round, says so, and keeps the feedback
   text so they can ask again.

Step 4 comes before step 5 on purpose. The student can only reply once the result is saved, so a
reply can't reach an actor that is still being suspended. A clean-up is tried three times, and one
that still fails is logged and costs an idle actor, never the answer. Accepting deletes the actor
in the background.

Each round runs as a task inside the API process. If the process dies, the job stays in `processing`,
and the next start-up runs every unfinished round again; the actor is reused. A run that finds its
round already finished or replaced changes nothing. A process never runs the same round twice, but
there is no claim across processes, so there must be one API instance.

If Postgres can't be reached, a round keeps retrying its database steps every 5 s, and so does
recovery at start-up, so a short outage doesn't cost a finished answer. Other errors are not retried:
the job stays in `processing` until the next restart.

## Rounds

- Round 1 answers the request. Each feedback adds a round to the same job.
- A round's answer is its `final` artifact (at most one per round).
- Feedback within the snapshot's lifetime restores the snapshot and appends the feedback as a new
  message. After that, a fresh actor rebuilds the conversation from the transcript in Postgres. The
  fake agent keeps no conversation, so today feedback only wakes the same actor.

## Timing

- The actor hibernates just before the result is saved; there is no idle wait.
- Review window: 48 h. A storage lifecycle rule deletes snapshots older than 3 days as a safety net.
- Notifications are in-app polling (about every 5 s). The poll endpoint repeats a few seconds before
  `updated_since` and the client de-duplicates by id, because commit time and `updated_at` can
  differ. Email and push come later.
