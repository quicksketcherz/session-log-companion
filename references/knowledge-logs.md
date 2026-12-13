# Knowledge logs: the full steps

*Moved word for word from `SKILL.md` on 2026-12-10 (harness trim). `SKILL.md` keeps the short version; this is the detail behind it.*

## Workflow 2: Knowledge logs

A knowledge log keeps **what we learned**: the gap, what works, why. (A thing we can make again is a **pattern**, and goes in the workflow library; a session often makes one of each, and they link to each other.)

### When to write one

- **Johno asks** ("document this", "log this as knowledge", "take note of this").
- **He engaged with it:** he asked a follow-up, tried it himself, or said "that makes sense". That is always a log, no judgement call. Offer it in the closing message (Workflow 4, Step 3).
- **He moved on without engaging:** your call at sl time, and only if it ties to the project or recent work. Otherwise it stays in the chat and isn't mentioned. *(2026-10-18 rimrock: side sessions and the contour lines → logs; the play_a missing file → dropped.)*
- **Not when a skill's `IMPROVEMENTS.md` line already covers it.** Check this session's new IMPROVEMENTS lines first; ask only when the knowledge is bigger than one line. *(2026-10-18: "we wrote an improvement for this … it keeps asking this.")*

### Step 1: Pick the shelf (don't ask)

**One central folder per Dropbox. The Dropbox the session log is in decides.**

| Session log in | Knowledge logs go to |
|---|---|
| personal (`Dropbox (Personal)/idocs26/`) | `idocs26/resources/knowledge-logs-JB/` |
| work (`PSAV Dropbox/John Barros/idocs26_for_work/`) | `idocs26_for_work/resources/knowledge-logs-for-work-JB/` |
| a colleague's vault | `<their main vault>/resources/knowledge-logs-<their initials>/` (make it, with the two shelves and a README) |

Inside, two shelves:
- **`tools/<tool>/`** — how an app works: `illustrator`, `after-effects`, `premiere`, `blender`, `git`...
- **`interests/<interest>/`** — how a kind of work goes: `presenter-xp`, `live-events`, `storyboarding`, `ai-agents`...

**Pick the shelf yourself and say it in one line:** "Saving to `tools/illustrator/`, since it's about how Illustrator works." Ask only when two shelves fit equally. A new `<tool>` or `<interest>` folder is fine; make it.

**TouchDesigner is the one exception:** a TD log always goes on TSC's shelf, `idocs26_for_work/areas/how-to-maintain-improve-the-touchdesigner-scaffolding-companion-skill/resources/touchdesigner-knowledge-logs/`, from any project. TSC's gotchas count (`count_waiting_gotchas.py`) reads only that folder. *(2026-10-19: 9 TD logs had piled up in a project where the count never saw them.)*

**Old logs stay where they are.** Never move a log from a project's `resources/*-knowledge-logs/` unless Johno asks.

### Step 2: Read the shelf's index

Open `<shelf>/README.md` (the shelf's table of contents; the top `README.md` lists the shelves). Note the logs on the same topic: they go on the new log's **Related:** line. **Every session writes its own new log; never append to an old one.** One file per session keeps each log small and its story whole, the way TSC's gotchas were split for the same reason. *(Replaced 2026-10-22: the 2026-10-18 jam said "add to an existing log"; Johno changed it to a new log with Related: links.)*

### Step 3: Write it

1. **Screenshots first** — Workflow 4, Step 0 applies to knowledge logs too.
2. **Stamp:** the session log's `YYYY-MM-DD-HHMM` (the session's start), so the two match.
3. **Read `references/knowledge-log-template.md`** and fill it: The Gap → Working Example → Why This Matters → Commands Used → Questions to Explore Next → Links, plus the optional *Test your understanding* block when he's learning a tool. If the file isn't in the project, read it from `~/.claude/skills/session-log-companion/references/`.
4. **The header carries `Session log:`** (the path back to this session's log) **and `Related:`** (from Step 2). Every log links back to its session log; the session log is where the client, the people and the file paths live.
5. **Save** as `<shelf>/YYYY-MM-DD-HHMM-Brief-Title.md`, or a folder of that name with the `.md` and `attachments/` inside when there are screenshots.
6. **Client names are allowed.** When the log names one, say so in one line as you write it ("this log names Lilly").

### Step 4: File it

- Add one line to `<shelf>/README.md`, under its topic: `- YYYY-MM-DD · [Title](file.md) — one line on what it holds`. A new shelf: make its README, and add the shelf to the top `README.md`.
- In the session log, link it under its Key Learning with `see notes:`.
- **GitHub:** the personal folder is the private repo `quicksketcherz/knowledge-logs-JB`; push it only when something worth sharing changed, not at every sl + dn (`references/filing-card.md`, 2026-11-24). The work folder: ask "ok to push this to GitHub?" every time (no work repo yet; some work knowledge must stay in Dropbox).

**Logs written after the session log:** same stamp, then add the `see notes:` line to the session log with "(added post-session)".

---

## Cross-referencing

The shared `YYYY-MM-DD-HHMM` stamp matches a session log to its knowledge logs and daily note:

```markdown
**see notes:** `idocs26/resources/knowledge-logs-JB/tools/illustrator/2026-10-22-1219-Laying-Out-Client-Print-Panels-In-Illustrator.md` — one section per print, with the fixes
```

The knowledge log points back with its `Session log:` line.
