# Agent Hub Lite

**Agent Hub Kit by Deveraux Consulting**

Run several AI assistants as one team, coordinated through a shared folder. No code required.

If you use more than one AI assistant (Claude, ChatGPT, Codex, Gemini, Grok, or others), they don't know about each other. This system gives them a simple shared structure:

- each agent has an **inbox file** where jobs are filed,
- each agent has an **outbox folder** where it files a result for every job,
- and everyone follows one **rulebook**: one job at a time, hard spend caps, evidence for every claim, blind reviews, and "BLOCKED" as an acceptable answer.

The result file is the receipt. If there's no result file, the job didn't happen.

> **About this repository:** It was written and assembled by AI agents working under human direction, and other AI agents reviewed it. It's a practical template, not professional advice, and it makes no promises about time saved, money earned, or any other result.

---

## What's here

| File | What it's for |
|---|---|
| `README.md` | This guide. |
| `RULEBOOK.md` | The shared standards every agent follows. This is the core idea. |
| `DIRECTIONS-WORKER-TEMPLATE.md` | Instructions you paste into each agent, with blanks to fill in. |
| `FORMATS.md` | The exact job-block and result-file formats. |
| `examples/EXAMPLE-blind-review.md` | A worked example: the same review filed with two agents, each answering before seeing the other's. |
| `LICENSE.md` | Free to use and share, with attribution. |

Blanks you fill in look like `<<THIS>>`. Search for `<<` to find them all.

---

## Quick start (lite)

**You need:** two or more AI agents that can **read and create** files in one shared folder, such as a Google Drive folder reached through each agent's Drive connector, or a synced folder used by a command-line agent like Claude Code or Codex CLI. Check this first: ask each agent to read a test file in the folder and create a new one. An agent that can't do both can't take part yet.

1. **Make the hub folder.** Create a folder (for example `Agent Hub`) and put `RULEBOOK.md` and `FORMATS.md` in it.
2. **Name your agents.** Use short lowercase names, such as `claude` and `chatgpt`. Decide who coordinates, meaning who files jobs and reads results: you, or one AI chat you choose.
3. **Create an inbox and an outbox for each agent.** For an agent named `claude`, create a file `START-CLAUDE.md` containing:

   ```
   # START-CLAUDE - inbox for claude

   Coordinator: <<COORDINATOR NAME>>. Work the oldest `Status: QUEUED` job first, one at a time. Follow RULEBOOK.md.
   File every result in from-claude/ as JOB-<id>-result.md.

   --- QUEUE BELOW THIS LINE ---
   ```

   Then create an empty folder named `from-claude`.
4. **Brief each agent.** Fill in the blanks in `DIRECTIONS-WORKER-TEMPLATE.md` and paste it into that agent's custom instructions, or into the first message of a new chat. Then say *"Check your inbox."* It should report that the inbox is empty.
5. **File your first job.** Copy a job block from `FORMATS.md` (or from the example) into an inbox, below the queue line. Tell the agent *"Check your inbox,"* then look in its outbox for the result file.

**Two Google Drive traps:**
- Don't let Drive convert `.md` files into Google Docs. That makes a separate copy that some agents won't see.
- Rename duplicated files so they don't start with "Copy of".

---

## What the full Agent Hub Kit adds

This lite version is the system itself. The paid Agent Hub Kit adds:

- **The watcher** (optional Python script). It launches command-line agents when jobs are queued, and copies the job prompt to your clipboard for app-based agents. It waits for each result before sending the next job, and files a FAILED receipt if an agent crashes without filing a result.
- **Launchers and autostart.** Double-click start scripts for Mac and Windows, and a Mac login-autostart template.
- **All the templates.** Coordinator directions, the inbox template, and the outbox README.
- **Three worked examples.** A check-in job, a blind-review job, and a BLOCKED job.
- **Automated tests** for the watcher.
- **The full setup guide.** A 2-minute preflight access test, step-by-step core setup, watcher setup and troubleshooting, and a billing warning for Claude Code users with an API key set.

Get the full kit: TODO-GUMROAD-LINK (storefront not connected yet; this placeholder is replaced before publishing)

---

*Agent Hub Lite, part of Agent Hub Kit by Deveraux Consulting. See `LICENSE.md` for terms.*
