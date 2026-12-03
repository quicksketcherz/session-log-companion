# SLC improvements

The inbox for fixing and improving this skill. Bugs and ideas land here while the user is working with an agent. Review it anywhere, including on the phone in a Claude cloud session, and pick what to patch.

**How it works**
- **Add:** one line per idea, as `- [ ] [YYYY-MM-DD] what went wrong or what's wanted — seen in: <project>`. Newest at the bottom of its group.
- **Done:** tick it, then write one line in `CHANGELOG.md` and delete it here.
- **Dropped:** a line in `zz-archives/said-no.md` with the why.
- **📰 An article idea** starts with 📰 and waits for a real session to need it; it doesn't count toward the kaizen.
- An agent that notices an SLC problem mid-session adds it here and says so in one line. It never patches SLC unasked.

---

## DN and SLC together
- [ ] [2026-09-26] Package DN + SLC together for sharing: one download, a readme saying DN to start and catch ideas, SLC for the session log. Check README.md and INSTALL.md before sharing (they still describe the discovery / learning templates and project knowledge-log folders) — seen in: claude-skills

_Two later ideas (old knowledge logs to the central shelves, a `share:` label) moved to `daily-notes/2026-12-02-0026-things-to-do-slc-builds-claude-skills.md` in the 2026-12-02 kaizen._

## From sessions
- [x] [2026-11-23] ✅ 2026-11-23 (step 1b in the filing card) **The filing card never asks about knowledge logs.** Since the card replaced Workflow 4 (2026-11-22), sl and dn skip "When to write one", so nothing worth a knowledge log gets offered. Add one line to the card: check *When to write one* and put each knowledge log under **I'll save** — seen in: MANULIFE2026 (Johno: "it doesn't mention anymore to do knowledge logs")
- 2026-11-25 · Artifact notes: publishing to an existing Artifact is refused until its live version is read; files outside the working directory must be copied to the scratchpad first; a published saved-settings file must be read before it is replaced; put a marker comment after the doctype, never before. (MANULIFE2026 stills v35)
- 2026-12-03 · filing: when the chat moved folder (`change_directory`) the chat's `.jsonl` moved to the new project's slug folder, so `filing_facts.py <old path>` failed. Find it with `find ~/.claude/projects -name <session-uuid>.jsonl`. Also, `filing_facts.py` counts only Johno's messages, so a long agent run inside one block reads as 0 min; the card could count agent events too. (from TD-SKETCHES26)
