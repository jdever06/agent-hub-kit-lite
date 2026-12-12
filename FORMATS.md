# Formats

Two formats keep the hub readable by people, agents, and (in the full Agent Hub Kit) the watcher script. Copy them exactly.

## Job block (appended to an agent's inbox by the coordinator)

```
## JOB <YYYY-MM-DD>-<NNN> - <short title>
- Filed: <date, time, timezone> by <coordinator name>
- Status: QUEUED
- Type: build | review | verdict | research | fix | plan
- Spend cap: <amount, or "none - ask before spending anything">
- Evidence: <links and file paths the job is based on>
- Task: <what to do>
- Done when: <the exact condition that counts as done>
```

Rules for job blocks:

- The heading line must start with `## JOB `, then the id, then ` - ` (space, plain hyphen, space), then the title. Keeping this pattern exact makes jobs easy to find (and is what the full kit's watcher script looks for). Type the hyphen yourself: some word processors turn it into a long dash. A plain hyphen is safest.
- The id is the filing date plus a 3-digit counter for that day: `2026-01-05-001`, `2026-01-05-002`.
- Status values: `QUEUED`, `IN PROGRESS`, `DONE`. (A BLOCKED or FAILED job keeps its status as-is; the result file explains.)
- "Done when" should be checkable by someone who didn't do the work. "Looks good" is not a finish line; "the file exists and lists X, Y and Z" is.
- The coordinator may add a dated `- Coordinator note:` line under a job later, for example to unblock it. Agents should read any notes before starting.

## Result file (filed in `from-<agent>/` by the agent)

File name: `JOB-<id>-result.md`, for example `JOB-2026-01-05-001-result.md`.

```
# JOB <id> - <title>
- Status: DONE | BLOCKED | FAILED
- Finished: <date, time, timezone>
- Spent: <amount, or "nothing">
- Summary: <what you did, in plain language, 3 to 6 lines>
- Evidence: <links, file paths, test output, measurements: proof, not claims>
- Notes: <anything the coordinator or owner should know; disagreements flagged here>
```

What the statuses mean:

- **DONE:** the "Done when" condition is met, with evidence.
- **BLOCKED:** you stopped on purpose (spend cap, missing access, missing approval, a secret was needed, unclear scope). Say exactly what is needed to unblock.
- **FAILED:** you tried and it didn't work. Say what you tried and what happened. (The full kit's optional watcher can also file a FAILED receipt on an agent's behalf when a command-line agent exits without filing one.)
