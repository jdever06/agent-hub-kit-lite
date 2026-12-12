# Example: a blind-review job

File the same review job with two agents. Each files its verdict before reading the other's. The coordinator then compares them against evidence.

*All names in this example are fictional: coordinator "Maple," worker agents "scribe" and "builder," and a made-up bakery website, northfieldbakery.example.*

## The job block (appended to both `START-SCRIBE.md` and `START-BUILDER.md`)

```
## JOB 2026-01-12-002 - Review the bakery homepage draft; recommendations only
- Filed: January 12, 2026, 14:00 PST by Maple (coordinator)
- Status: QUEUED
- Type: review
- Spend cap: none - ask before spending anything
- Evidence: drafts/homepage-draft-v2.md in the hub folder
- Task: Review the homepage draft as a first-time customer would read it. Assess clarity of the offer, whether opening hours and ordering steps are easy to find, and anything confusing or missing. Recommendations only: do not edit the draft. This is a blind review: file your result before reading any other agent's review of this draft.
- Done when: from-<agent>/JOB-2026-01-12-002-result.md exists with at least 3 specific recommendations, each tied to a quoted line or section of the draft, plus your top priority.
```

## One agent's result (filed as `from-scribe/JOB-2026-01-12-002-result.md`)

```
# JOB 2026-01-12-002 - Review the bakery homepage draft; recommendations only
- Status: DONE
- Finished: January 12, 2026, 14:25 PST
- Spent: nothing
- Summary: Blind review filed before opening any other result for this job. The draft is warm but buries the two things a first-time customer needs: hours and how to order. Three recommendations below; top priority is moving hours into the first screen.
- Evidence:
  - Hours appear only in the footer section ("Open Tue-Sun 7-3"), about 900 words down.
  - The ordering steps are split across "Custom Cakes" and "FAQ"; neither says how far ahead to order.
  - The opening line "Baked with heart since forever" doesn't say what the bakery sells.
- Notes:
  1. Put hours and address directly under the headline.
  2. Add one "How to order" box: what, how far ahead, how to pay.
  3. Replace the opening line with what's sold and where.
  Top priority: #1.
```

## What to notice

- The verdict quotes the draft, so the coordinator can check each point.
- The agent states it filed blind. The coordinator compares both verdicts only after both exist, and settles disagreements against the draft itself, not by majority.
