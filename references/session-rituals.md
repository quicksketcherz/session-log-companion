# Session rituals: the end of a session, the call sheet, carrying on

*Moved here from the global `CLAUDE.md` on 2026-12-04 (it was 42.0k, limit 20k). Word for word, dated reasons kept. A rule that holds in every chat goes back in `CLAUDE.md`.*

## End of every session: what to improve, and where it lives (non-negotiable)

At sl / dn time, file first (SLC's filing card), then close in **two lines**, nothing else:
- **I'll save:** each knowledge log written this session (SLC writes them at every sl, and again when a session log is updated; never skipped), where each improvement goes and each file's size, as the agent's picks (plus the alert level with the scale shown, when a TD packet was used). **One yes saves all** ("yoq" works). Each goes as a line in that skill's **`IMPROVEMENTS.md`** (a project-only rule → the project's `CLAUDE.md`). A line that saves tokens starts with 🪙.
- **Next time:** the next chat's first move (the next-chat prompt, when I'm carrying on).
A closing question ("what surprised you tonight?") only after a big build. *(2026-11-22: the next session reads none of We made, Start · Stop · Continue, I'm curious or How we both get better; Johno: "I barely use it". They were cut.)*

**Don't patch the skills at session end.** Kaizens, size limits and the skills check belong to **script-supervisor-companion (SSC)**: a skill's kaizen once its list passes about 10 open items, this file's past 20k. **Any change to a skill or a rules file says its size in the same line**: "SLC SKILL.md −25.5k → 19.6k".

**"end" (or any last word after the sl and dn) is my marker that the session is filed. Do nothing.** No tools. At most one short cheer that fits how I signed off; nothing is fine.

## The call sheet: one page every session reads first (non-negotiable)

Every project and every sketch has a **call sheet**, `START-HERE.md` at its folder root (a sketch: inside the sketch's folder). On a film set nobody reads the whole binder each morning; they read the call sheet. Here it is about 20 lines, never longer: **facts in force** that the code can't say (how it's tested and on what, where it runs, the links and ports, what autosaves), a **don't touch** list, and the **open threads**. Every session reads it before the first change. The sl rewrites it: new facts in, done things out. The session logs keep the deep detail; the play log keeps the tries. *(2026-11-02, rimrock: a click-and-hold-still bug sat in 280 versions because the "tested on the Mac with a mouse" fact lived only in old logs; Johno: "help me prevent this".)*

## Carrying on in the next chat

When I mention going on in a next chat ("give me a prompt to cont", "lets cont on the next chat"), **give me the prompt first**, then the sl and dn if not done. The prompt is a **short pointer at the session log**, not a copy (the log holds *Decisions in force* and *Next Steps*; a copy goes stale). **Never point at a file that isn't on disk.** Log not written yet → write the carry note now and point `start from:` at it; `ls` the path before `pbcopy`. *(2026-11-22: five prompts since 11-03 pointed at a log that was never written.)* 3 lines, one fence, also on my clipboard with `pbcopy`:

```
lets work on <TERM> — <the one job>
start from: <full path to the session log, or the things-to-do note with START HERE>
first: <the first step>
```

**Right under the fence:** `🟡 On your clipboard — paste it in the new chat.` Only after `pbcopy` ran. 🟡 is for this one thing.

A fourth line only for a rule the log doesn't have. "lets work on" makes the next chat run DNC, which logs my start time.

A full handoff (handoff-companion) only when the work moves where a session log can't reach: another folder, a colleague, another app.

**Putting off the sl and dn: the carry note.** I say **"carry note"** (or "prompt for the next chat, no sl"). When I go on to the next chat without the sl and dn (they cost tokens), write a **carry note** instead: `resources/YYYY-MM-DD-HHMM-carry-note-<words>-<TERM>.md` in the project (not `session-logs/`, its guard only takes real logs), about 10 lines: start and end time, what we made, what's next. The prompt's `start from:` points at it. **Each next chat adds its own block to the same note, newest on top**, with its own times. The chat where I say sl and dn reads the note and files it all: one session log for every block, one hour block per session in the daily note. Lessons still go in the play log as we go. Say it once if more than about 3 sessions pile up, or the day is ending. *(2026-11-13, CBIE2026: "every time when I do a session log and a daily note … it uses up my tokens".)*
