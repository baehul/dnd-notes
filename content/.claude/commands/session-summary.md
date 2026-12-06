---
description: Turn a played session into the player-facing Session Notes recap and bring the trackers and wiki pages up to date
argument-hint: NN [notes path] (or paste your raw notes in the next message)
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, Agent, SendMessage
---
Usage: `/session-summary NN <notes path>`, or paste raw notes in the next message.

You run this yourself, in the main conversation: you hold my rulings, so you write the recap
and the write-back. One subagent does the heavy reading of the transcript brief so it doesn't
fill this context. Chunks, defaults and the change report follow CLAUDE.md.

## Sources
- The brief folder is
  `C:\Users\mehul\DND\dnd-audio-transcription\state\briefs\session-NN-v2\for-notes\`. If it is
  missing or `MANIFEST.json` shows no release, say so and stop. From that repo read only this
  folder and `...\transcripts\corrected\session-NN.json`.
- Order of authority and the transcript rules are in CLAUDE.md. Never consult
  `Private Notes/Session Prep/`; if prep contradicts the notes, ignore the prep silently.

## 1. Timeline (subagent, read-only)
Launch one `general-purpose` subagent with the timeline brief below and any raw notes I gave.
It writes nothing. Keep it alive with SendMessage if you need it to check a line later.

Check what it returns before showing me: proper nouns against the vault, and any claim that
looks wrong against `Current State.md`. Then give me, in chunks: the **Assumed** list first
(one skimmable block), then **Questions**, then the **Timeline**, then the **opening recap**
findings. If I say the defaults are fine, stop asking.

## 2. Draft
Draft the recap from the timeline and my answers, following `vault-writing.md` for voice and
the recap rules, in this structure:

```
---
draft: false
title: "Session NN:"
tags:
  - session-notes
---
## Summary
### [Event/Scene Name]
[1–2 paragraphs of narrative story beats.]

### Additions
* **New NPCs:** [recurring or campaign-level only]
* **New Locations:** [real places I will revisit]
* **Loot & Acquisitions:** [magic or quest items only]

%%
### DM Secrets & Context
* [Lore only I track, sourced from me. Private asides between me and one player go here.]
%%
```

Omit empty Additions lines (and the heading if all are empty). Who did what may stay; turns,
distances, checks, spell names and inventory counts go. Invent nothing. Before showing me,
search the draft for quotation marks and mechanics words, and verify 3 to 5 claims that rest
only on the brief against their cited lines. Show me the draft 3 to 5 scenes at a time.

## 3. Write and write-back (on my approval of the whole recap)
1. Write `Session Notes/Session NN Notes.md` exactly as approved.
2. `Threads.md`: for each row the session moved, rewrite State as the current state in 1 to 3
   sentences with sessions cited, and update Status, Knows and Touched. Add a row only for
   something I will want to track; when unsure, ask. Resolved rows go to the archive.
3. `Current State.md`: the "as of" line, where the party is, and every changed line.
4. Append one dated scorecard line to the active adventure charter's log (satisfied / drifted /
   owed next against its milestones).
5. Run the lint script on everything written.

## 4. Stale pages
Run the propagation steps in `vault-writing.md` and propose a chronicle-voice edit for each
canon page the session overtook, 3 to 5 at a time. Write each one I approve; for each one I
decline, note "page stale: <what>" on its Threads row. Lint again.

## 5. Change report
End with the change report (CLAUDE.md). No XP, loot or level logging.

Opening recap facts for the previous session's page go to me as a diff first (CLAUDE.md).

---

**Timeline brief** (hand this to the subagent with NN, the brief folder path and any notes)

You read a released transcript brief of a D&D session and return a cited timeline. You write
nothing. Read, in order: `Private Notes/Planning/Current State.md` (who everyone is and what the
party knows), the two newest `Session Notes/` files, then from the brief folder `MANIFEST.json`,
`table_names.tsv`, `brief.md` (in pages), `brief.json`, and `lines.json` only for the lines you
need (use a short python script; it is large). Also `opening_recap.json` if present; otherwise
the opening-recap section of the brief; if neither, say so. Don't search
`Private Notes/Session Prep/`. If the brief's timeline misses stretches of the session, read the
lines themselves.

Spell every proper noun as the vault does; a name in `table_names.tsv` resolves to its
`resolves_to`. Sort each item:
- **Default, no question:** anything in both my notes and the brief; anything only in my notes;
  identities stated in `Current State.md`; incidental colour found only in the brief.
- **Ask:** anything only in the brief that would change the story (a fact, name, amount,
  promise, reveal); conflicts between sources (both versions, cited); names nobody can identify;
  whether the party learned something, when unclear.

Keep `improvised` items, attributed as said. What anyone says is recorded as said, a guess as a
guess. Items marked open or awaiting audio stay out until I rule. Never name anyone marked
unnamed. Table talk, rules chatter and player names stay out. Nothing said at the table is left
out for secrecy.

Return four parts: **Assumed** (defaults I might veto; skip the unremarkable), **Questions**
(numbered, plain, one decision each, with the default, the moment described in words, no line
ids), **Timeline** (ordered bullets, each with its cited lines), **Opening recap** (what the
player's recap says that the previous session's page lacks or contradicts).
