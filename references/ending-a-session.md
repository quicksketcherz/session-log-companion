# Ending a session (sl alone, claude.ai, the rare cases): the full steps

*Moved word for word from `SKILL.md` on 2026-12-10 (harness trim). `SKILL.md` keeps the short version and the hard guards (pre-flight, template first, screenshots first). In Code, "sl and dn" uses `references/filing-card.md` instead.*

### Keep filing cheap: a fresh helper, few steps

**Every step at filing re-reads the whole chat.** On 2026-11-13 (CBIE2026) the chat was about 273k tokens by then, and the sl + dn took 21 steps: **23 % of the chat's tokens**, for files that need about 15k. Johno: "my gosh, 23%". So:

1. **Few steps.** Do the reads together in one message (template, captures, image extract, times, the things-to-do note, the call sheet), then write in one or two messages. Aim for about 8 steps, never one read per step.
2. **A fresh helper writes the files.** After the closing question, write a short brief (what we made with links, decisions in force, problems and fixes in one line each, the start stamp and active blocks, the jsonl path, every file path, the session log and daily note names, which to-do items to tick or add, the call sheet lines to change) and hand it to a subagent (`Agent`, `general-purpose`). It reads this skill and DNC's filing files, extracts the images, writes the session log, the daily note, the to-do changes and the call sheet, and reports the paths. Its steps read about 30k, not the whole chat. Then check its files and send the closing message.
   - The brief is all it knows: a thin brief makes a thin log. Point it at the play log, which already holds the session's tries.
   - A short chat (well under 100k) can still file here, in few steps.

### Step 0: Extract every image from the session jsonl FIRST

Before anything else. Every screenshot Johno posted is pulled out, checked that it belongs to this project (an `@`-referenced note folder drags its images in too; prune them), and saved into the log's `attachments/`, which makes the log a folder. Never ask. Never skip because the image was already described. **Run the extractor again just before saving**: he often posts one more. How, and the folder shape: `references/attachments.md`.

**The one exception: DNC owns the images for this block** when it files a *folder* note for it (the normal case). Then the log links to the daily note's `attachments/` instead of copying. One copy, never two, never zero.

### Step 1: Prepare

1. **Read `references/session-log-template.md` now**, before gathering, so the required sections are in mind while you look.
2. Find this chat's jsonl (`~/.claude/projects/<project-slug>/<session-uuid>.jsonl`). Its **first user message's timestamp** (in Toronto time) is the session's start and the log's stamp, never filing time and never a guess.
3. Make `session-logs/` if it's missing.

### Step 2: Review the whole chat before writing

**Go through the entire chat first.** Look for:
- "document this later", "log this as knowledge", "take note of this", "note it", "remind me to document"
- "update the guide", "fix the guide", "the guide says X but Y works", "add to the project docs"
- screenshots or files he said to document, or info he asked to pull from another chat
- **every `note.` and `fleet` line.** Don't trust memory; run:
  ```bash
  python3 ~/.claude/skills/session-log-companion/scripts/list_captures.py <this chat's jsonl>
  ```
  It reads messages sent while the agent was working too (stored as `queued_command` attachments). Each capture lands somewhere (a knowledge log, an `IMPROVEMENTS.md`, memory, a things-to-do note, this log) and the log's **Notes captured** section lists where.

Also gather, for the closing message:
- **Knowledge logs** by the rules in Workflow 2 → *When to write one*.
- **Feels:** did this session teach a feel or a motion rule (a timing, ease, spring, hold, idle, loop or transition he liked, or called too fast)? Each one goes to MGC: a named feel into `library/feels.json`, a rule into `references/motion-design.md`. MGC only catches feels live, so the will-o-wisp feels sat unfound in a knowledge log until he asked (2026-10-14).
- **Patterns:** anything built this session that another sketch or project could use (an ops panel, a test dummy pose, a template, a page), with where it would live and which kit packets it links to. Each becomes a workflow library row on his yes.
- **Stale patterns:** run `python3 ~/.claude/skills/script-supervisor-companion/scripts/check_patterns.py --quiet`. Each pattern it flags (its **Source:** files changed after its "checked" time) gets this session's changes written in and its "checked" time bumped, listed under **I'll save** with the README's size. Nothing changed for the pattern → just bump the time. A new pattern gets a **Source:** line. Johno, 2026-11-06: "i wish its automatic".
- **Play logs:** for each thing worked on (a construct, a packet, a sketch, a model, a comp, a cue sheet, a draft), its `play-log-<thing>.md` (in a project or sketch: its `resources/`; a construct: its own folder) has this session's tries: tried → kept / dropped → why, newest on top. Missing → make it from `references/play-log-template.md`. A line that holds beyond that one thing is offered for the skill's gotchas or `IMPROVEMENTS.md`.
- **Improvements:** what to change in how we work, each with its home (global `CLAUDE.md`, a project `CLAUDE.md`, a skill's conventions, or a skill's `IMPROVEMENTS.md`).

### Step 3: The closing ask — two turns, then write

**Turn 1, before writing anything: one closing question that fits the session**, its kind in two words:
- a build that landed → "what surprised you tonight?"
- stuck → "what would have made it easier?"
- ideas → "which one do you carry?"
- playtest → "where would a friend get lost?"
- no why yet → "why would someone walk up, and what do they leave with?"

"Anything else before I file?" is the fallback. Either way, work often keeps going after the sl; asking first saves patching the log three times (2026-10-17). His answer can be a whole reflection: it goes into the log.

**Turn 2: one message with everything to approve** (his global `CLAUDE.md`, *End of every session*, has the shape: We made · Start · Stop · Continue · I'll save · Next time · I'm curious). Under **I'll save**, one line each, as your picks: each knowledge log and its shelf, each improvement and its home with the file's size, feels for MGC, patterns for the workflow library, play-log lines, and (TD) the alert level with the scale shown. **One yes saves all** ("yoq" works). If he jams past it, go with the picks and say so in one line.

The session log's own folder goes on a 🟢 line: "🟢 The session log goes in `td-project-templates-JB/session-logs/`."

### Step 4: Write the session log

1. **Echo the PRE-FLIGHT line** (Bash, its own call).
2. **Name it.** When DNC gave a worksession title (alone in a fence: `YYYY-MM-DD-HHMM-worksession-short-description-TERM`), use that exact string as the filename (`<title>.md` or `<title>/`) and the heading (`# Session: <title>`), and add one row to Files Created/Modified: `` `<title>` `` | — | worksession title. Otherwise `YYYY-MM-DD-HHMM-Session-Title`. The stamp is the session's start (Step 1). **When a next-chat prompt reserves a log name, take its stamp from the jsonl's first user message too**, never a round guess (0300 vs the real 0308 left the log and the note on different stamps, 2026-10-19).
3. **Fill every section of the template.** Link knowledge logs under their Key Learning with `see notes:`. List only project files in Files Created/Modified. Add *Guides to Update Later* when there are some.
4. **Save** to `session-logs/<name>.md`, or `session-logs/<name>/` with `attachments/` when Step 0 found screenshots.
5. **A side session's log** links to the main session's log both ways at write time: `references/branched-log.md` → *Side sessions*.

**SL and DN together** ("sl and dn"): write the session log first, run DNC to file, then come back and fill two links: `see notes:` to the daily note, and **Next Steps** as one line pointing at the things-to-do note DNC filed (`→ daily-notes/…-things-to-do-….md`). That note is the only live list. *How the Session Went* stays in the log (since 2026-11-22 the daily note is a 5-line index card and no longer has it). Without DN, Next Steps stays a list.

**Required sections:**
- **How the Session Went** (without DN): five short lines — set out to · what happened · why the gap · worked well · try next time (one change in how we work together, not a task). After Notes captured, before Decisions in force.
- **Decisions in force**: just above Next Steps. The rules that still hold next time ("720 × 1280", "the build moves to `candle-flame/`"), one line each. "None new" if nothing was decided. Workflow 1 reads it, so the next chat doesn't re-argue it.
- **Patterns**: what was saved to the workflow library this session, or offered, one line each with its path. Leave it out when none.

**Keep it concise:** "see notes:" instead of copying a knowledge log in; the why behind decisions, not only the what; the texture of how the work went. No header block (date, model, platform), no Applications Used table, no Knowledge Logs table, no "Session ended" line. Code in a log always says where it's used, what it does, and how it connects.

### Step 5: Update guides and docs

If the project keeps guides (setup, quick reference, troubleshooting), apply what this session proved: version differences, corrections, steps that needed clarifying. Update only the relevant sections, and list them under *Guides Updated*. Guides should match what really works, not the first research.

### Step 6: Confirm

Say where the session log went, the knowledge logs (with links and shelves), the guides updated, and the push. If a knowledge log came up that wasn't written and it fits *When to write one*, offer it now in one line.
