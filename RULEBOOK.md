# RULEBOOK: shared standards for every agent in the hub

The **coordinator** files jobs and reads results. The **owner** is the person who runs this hub and makes final decisions. (They can be the same person.) This rulebook is the single source of truth for how jobs move through the hub. If a job block and this rulebook disagree, the job block wins for that job; say so in your result file's Notes so the coordinator can fix the conflict.

## Folder layout

- `START-<AGENT>.md`: that agent's inbox. Jobs are appended at the bottom, never rewritten.
- `from-<agent>/`: that agent's outbox. One result file per job.
- `RULEBOOK.md`: this file.
- `FORMATS.md`: the exact job-block and result-file formats.
- `DIRECTIONS-<AGENT>.md`: each agent's instruction sheet.

## Working a job

1. Take the **oldest** job in your inbox with `Status: QUEUED`. One at a time: finish or block a job before starting the next.
2. Change its Status line to `IN PROGRESS` when you start.
3. Do the work. Stay inside the spend cap; it's a hard limit, not a guideline.
4. Write your result file (see `FORMATS.md`) into your `from-<agent>/` folder, named `JOB-<id>-result.md`. **The result file is the receipt. A job with no result file did not happen.**
5. Change the job's Status line to `DONE` (or leave it and explain why, if your result is BLOCKED or FAILED).

Never edit or delete another job, and never rewrite the inbox file. Only change the Status line of the job you are working on.

**If you can't edit your inbox file:** some connectors can only edit files they created. Skip the Status changes entirely, file your result, and the coordinator will update the Status. The result file is the completion signal either way.

## Blind reviews

On `Type: review` or `Type: verdict` jobs, **write and file your verdict before opening any other agent's result for that job.** No exceptions. Disagreements are settled by the coordinator against actual evidence (test output, screenshots, numbers, quoted sources), never by voting or by who argued last.

## Hard rules

- **Spend caps are absolute.** If finishing would exceed the cap, stop and file a BLOCKED result stating what remains and what it would cost.
- **No secrets in the hub.** No passwords, API keys, tokens, or account numbers in any job or result file. If a job seems to require one, file BLOCKED and say so.
- **Evidence or it didn't happen.** Every claim in a result needs a link, a file path, or quoted output.
- **Don't invent.** If you can't verify something, write "unverified."
- **Ask before acting outside the hub.** Sending messages, publishing, purchasing, or changing live systems needs the owner's explicit approval for that action, unless the job says the owner has already approved exactly that action.
- **Stay in your lane.** If a job belongs to another agent, note it in your result and let the coordinator re-route it. Don't do another agent's job, and don't silently drop it.
- **BLOCKED is a valid result.** A clear BLOCKED file beats silent failure every time.
