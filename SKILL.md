---
name: session-log-companion
description: Project session companion for documenting work sessions, creating knowledge logs when discovering or learning something, and saving preferences to CLAUDE.md. Use when user says "start a session", "create session log", "do slc", "lets do slc", "do sl", "do a session log", "summarize this session", "document this discovery", "create a knowledge log", "I want to improve how you work with me", "remember this preference", "let's continue", "continue from last session", "pick up where we left off", "what should I work on next", or any session/documentation-related request. Also trigger when user says "log this tangent", "log this branch", "make a tangent log", "make a branch log", "spinoff log", or "branched session log", or when one chat covered two projects belonging in two different folders — see references/branched-log.md before suggesting a split. Also trigger when user mentions being stuck, hitting an impasse, needing to understand concepts, or wanting to capture learnings.
---

# Session Log Companion (SLC)

Writes the **session log** at the end of a work block, and **knowledge logs** on the central shelf, so what we did and what we learned can be found again. DNC logs the time and files the daily note; SLC writes the logs.

## Before you start

- **Words:** read the index `resources/terms-and-phrases-<initials>/README.md` in the person's main vault folder (Johno: `idocs26/resources/terms-and-phrases-JB/`), then only the topic file you need; make it if missing. A word we settle goes in its topic file the same turn.
- **Workflow library** (was the workflow library): read `resources/workflow-library-<initials>/workflow-library-<initials>.md` (work: `idocs26_for_work/resources/workflow-library-for-work-JB/`) to find packets, templates, kits, looks and pages. "Save the pattern" adds a row; "replicate X" makes one from it.
- **Session rituals:** `references/session-rituals.md` (the end of a session, the call sheet, carrying on, carry note). Moved here from the global `CLAUDE.md` on 2026-12-04.

## The rules that always hold

1. **Run the workflow, every step.** Never write a log file as a shortcut. If you notice you're about to, stop and go back to Step 1 of that workflow.
2. **The template is the spec, not an old log.** Read `references/session-log-template.md` before writing a session log. Opening a previous log to see "how it's laid out" silently drops whatever that log left out (it went wrong on 2026-08-22 and 2026-09-07).
3. **Screenshots are extracted first, never asked about** (Workflow 4, Step 0). Every log type.
4. **Knowledge logs go on the central shelf** (Workflow 2), never a project's `resources/`.
5. **Preferences go to `CLAUDE.md`** (Workflow 3). SLC writes no preference logs.
6. **Print the pre-flight line before writing a session log** (below).

### Pre-flight — emit this before writing any session log

```
PRE-FLIGHT — template: read (N sections) · knowledge logs: asked/none · screenshots: extracted/owned-by-DNC · notes: N caught / N placed
```

**In Claude Code, print it with a Bash `echo` in its own tool call,** then send the Write in the next message. A hook (`scripts/preflight_gate.py`, added by `scripts/add_preflight_hook.py`, see INSTALL.md) blocks a new `.md` in a `session-logs/` folder when no PRE-FLIGHT line is in the transcript since the last session log. A line in the same message as the Write isn't on disk yet when the hook runs, so it must be its own call. Edits to an existing log aren't checked. On claude.ai there is no hook; the line still comes first.

`notes` counts the `note.` / `fleet` lines from `list_captures.py` (Workflow 4, Step 2); `0 caught / 0 placed` is fine, leaving the field out is not. **If a field can't honestly be filled, stop and do that step.** A step you have to report on is a step you notice skipping.

---

## Workflow 1: Starting or continuing a session

"start a session", "let's continue", "pick up where we left off", "what should I work on next" → read `references/continue-session.md` and follow it. In short: ask what he wants to work on, then how much time, then read the last 5 session logs' *Decisions in force* and *Next Steps*. A "lets work on X" opener is DNC's (it logs the start).

---
## Workflow 2: Knowledge logs

A knowledge log keeps **what we learned**: the gap, what works, why. (A thing we can make again is a **pattern**, and goes in the workflow library.) **Read `references/knowledge-logs.md` before writing one** (when to write, the shelf, the index, the template, filing).

The short version:
- **Johno asks, or he engaged with it** (a follow-up, tried it, "that makes sense") → always a log. Moved on without engaging → your call, only if it ties to the project.
- **Central shelf, never a project's `resources/`:** personal `idocs26/resources/knowledge-logs-JB/`, work `idocs26_for_work/resources/knowledge-logs-for-work-JB/`. `tools/<tool>/` or `interests/<interest>/`; pick it yourself and say it in one line. TouchDesigner logs always go on TSC's shelf.
- **Every session writes its own new log**, stamped with the session log's `YYYY-MM-DD-HHMM`, with `Session log:` and `Related:` in the header, one README line to file it.

---

## Workflow 3: Preferences go to CLAUDE.md, not a log

"remember this", "make this a pref", "I want to improve how you work with me" → save it where agents read it, and say in one line where it went:

- **How he works with any agent, across his work** → his global `CLAUDE.md` (`idocs26/resources/my-claude-preferences/CLAUDE.md`, then commit and push that repo).
- **One project only** → that project's `CLAUDE.md` or memory.
- **How one skill works** → that skill's `IMPROVEMENTS.md`.
- **How he writes daily notes** → DNC's `references/learned-patterns*.md`.

The global `CLAUDE.md` has the same rule under *Where my preferences get saved*; it wins if the two differ.

---

## Workflow 4: Ending a session

**"sl and dn" in Code: follow `references/filing-card.md` and stop there.** It replaces this workflow's steps, the template and DNC's filing guides for a worksession: one script for the facts, **the knowledge logs (step 1b, never skipped)**, the session log, a 5-line daily note, push. About 4 steps. The steps below are for an sl alone, claude.ai, and the rare cases the card names. *(2026-11-22: a 10-minute kaizen's filing read about 70k of rules for two short files.)*

**An sl alone, claude.ai, or a rare case: read `references/ending-a-session.md`, every step.** In short: keep filing cheap (few steps, a fresh helper writes the files in a long chat) → Step 0 extract every image first → Step 1 read the template, find the jsonl and its start stamp → Step 2 review the whole chat (`list_captures.py`, knowledge logs, feels, patterns, play logs, improvements) → Step 3 the closing question, then one message to approve → Step 4 print PRE-FLIGHT, name and write the log (How the Session Went, Decisions in force, Patterns) → Step 5 update guides → Step 6 confirm.

---

## Branched / tangent logs

One chat covered two bodies of work that belong in two different folders, or he says "log this tangent" / "log this branch" / "spinoff log" → `references/branched-log.md`. Suggest a split only when all four hold: a different project or area, its own artifacts, it could stand alone, and the two logs would land in different folders. Ask once, naming both halves.

---

## Reference files

- `references/session-log-template.md` — the session log's sections (the spec)
- `references/knowledge-log-template.md` — the one knowledge-log shape
- `references/play-log-template.md` — the play log next to each thing we make
- `references/attachments.md` — extracting screenshots, folder-logs, who owns the images (DNC or SLC)
- `references/continue-session.md` — starting and continuing a session
- `references/knowledge-logs.md` — knowledge logs, the full steps (shelf, template, filing)
- `references/ending-a-session.md` — ending a session, the full steps (sl alone, claude.ai)
- `references/branched-log.md` — branched, tangent and side-session logs
- `scripts/list_captures.py` — every `note.` / `fleet` line in a chat (keep it the same as DNC's copy)
- `scripts/preflight_gate.py`, `scripts/add_preflight_hook.py` — the pre-flight hook

## Works with the other skills

- **DNC** (daily-notes-companion) — logs start times, shows open things-to-do, files the daily note. The only one that records time.
- **SLC** — the session log and knowledge logs at the end.
- **TSC** — builds in TouchDesigner; its knowledge logs go on its own shelf.
- **LC** — lays out in After Effects, Illustrator, Figma and decks.
- **MGC** — gets the feels caught at sl time.
- **SSC** (script-supervisor-companion) — checks every skill and the workflow library, and runs the kaizens.
- **Review Companion** — tallies the hours DNC logged.

## Improving this skill — `IMPROVEMENTS.md`

When something about **how SLC works** goes wrong or could be better, add one line to `IMPROVEMENTS.md` in the format written there, and say so in one line. Don't patch SLC unasked; it gets a kaizen once its list passes about 10 open items. History and the why behind each rule live in `CHANGELOG.md`.
