---
tags:
  - workflow
draft: true
---
# Workflow Log

DM-only. Friction notes on how the assistant setup is working, used as the input to the next audit of `.claude/`. One dated line per event: a fact the DM had to correct, a question that had an obvious default, a step that had to be redone, an agent result that went unused or was wrong, or a remark from the DM about how the process felt. Routine launches and steps that went as planned are not logged. Appended automatically during `/cycle`, `/session-summary` and `prep`; nobody needs to ask.

## Round 1 changes (2026-11-16)
Setup redesigned after the first audit: `Current State.md` digest added and read first by everything; `Threads.md` slimmed to current state; defaults taken with an "Assumed" list instead of questions; diffs shown only for player-facing pages; pushback scaled to impact; creativity by layer; Adventure Designer agent retired into the `prep` skill; charters reduced to minor-arc and adventure files with a session log; `/cycle` and `statblock` added; conventions gathered in `.claude/rules/vault-writing.md`; lint script and hook added.

## Things to watch in Session 33's cycle
- Does anything state an out-of-date fact despite the digest?
- How many questions get asked, and how many of them had an obvious default?
- Does the prep "Decided so far" list actually stop drift?
- Is the Showrunner report useful at one screen, or noise?
- Which agent launches paid for themselves?
- Does the D&D Beyond procedure work first time?

## Log
- 2026-11-16 (setup) — Lint found an unclosed `%%` block on `Broomhilda Bonebelly.md` (3 markers, last one opens at line 32 and never closes). Raised with the DM.
- 2026-11-16 (catch-up) — DM narrowed the page catch-up: pages are background, so only fundamental changes go on them; event-style additions (Varius, Magnus) rejected. Sweep prompts over-collected because "missing a development the party witnessed" counted as stale. Rule added to vault-writing.md. Lesson: ask what belongs on a page before sweeping.
- 2026-11-16 (catch-up) — Agents launched: 2 Sonnet sweeps (61 pages, ~326k tokens). Used: Eobard, Sylas, Alexandra, item-holder and status findings. Not used: roughly half the proposals (event additions).
- 2026-11-16 (catch-up) — Earlier "leave untouched" ruling on Eobard and Alexandra pages lifted by the DM today; Session 19 recap still untouched.

- 2026-11-16 (catch-up) — Finished. Written with approval: Eobard (+ House Aurum entry), Sylas (published), Alexandra (published, vanishing line cut by the DM as short-term), Bloos (published as is), Jitterhop (Project Genesis made visible). Declined under the page rule: item bearers, captives on pages. 14 questions asked across the catch-up; the DM narrowed my proposal on 3 of them, each time toward "less on the page".
- 2026-11-16 (catch-up) — Still owed, not done: tell Collin's player his synced page still describes black hair and brown eyes (gold since S29).
- 2026-11-16 (verification) — Loremaster test on Collin passed: read Current State first, grepped Threads, no "cover" wording, 32k tokens, 13 seconds. Wobble: called Collin's player-private background "stale"; player-authored `%%` text is not ours to call stale.
- 2026-11-16 (cycle step 4) — Showrunner launched once (Opus, 67k tokens) for the S33 report plus charter currency. Report used whole as the prep file's Arc fit section; adventure charter draft written. It flagged Twilight as unserviced for 4 sessions, which nothing else had surfaced.
- 2026-11-16 (charters) — DM corrected the adventure model twice: adventures are islands; voyages are never adventures but self-contained downtime inside or between them. The Showrunner's old definition (3 to 4 sessions around a plot point) produced a wrong charter, and my first restatement of the DM's answer was only partly right. Rule now in the Showrunner file and the charter template. Lesson: restate a new rule back in the DM's terms before building on it.
- 2026-11-16 (charters) — I created the Session 33 prep working file before the DM had agreed setup was finished. The DM asked to confirm setup is complete first.
- 2026-11-16 (setup close-out) — Minor-arc charter fully reconciled through S32; Planning Backlog retired after its live content (the Restitution coffer, the Ettercap leave, design rules, open items) was folded into the charter. The backlog was not empty: my earlier summary of Luwei's terms to the DM had left out the Restitution and the Ettercap leave because I had only read the charter.
- 2026-11-16 (setup close-out) — October magic-item rulings and D&D Beyond reference moved from the unused memory folder into Magic Item Rarity.md. Most rulings were already in that table.
- 2026-11-16 (cycle step 5) — Resumed /cycle 32 at prep. Showrunner not relaunched (its report is already the working file's Arc fit). Loremaster launched once for the Jade Fragment brief (places, cast, Luwei's terms, Twilight hooks, Design Library fits).
- 2026-11-16 (cycle step 5) — DM reversed the Restitution: Otis plants Whisper Reeds in Luwei's garden instead of carrying a coffer to the aboleth. The S32 prep and the reconciled charter disagreed on it; asking was right. Defaults on the old S32 prep's open items accepted as given.
- 2026-11-16 (cycle step 5) — DM corrected my reading of 'his garden': the party's Lair, not the Jade Fragment. I had assumed instead of asking, although it was ambiguous and the stakes were high; the Assumed list caught it.
- 2026-11-16 (cycle step 5) — DM took both defaults (no fire quote; Luwei curious and noncommittal toward the Cult).
- 2026-11-16 (cycle step 5) — Compiled S33 prep. Continuity Auditor and Showrunner launched together, once, on the locked document.
- 2026-11-16 (cycle step 5) — Auditor result used: 6 significant, 8 minor; one minor was wrong (Cletus's fence is in S31:11). Showrunner fit check used: two significant (Vaxen thin; reeds and the mole). Two of the auditor's significant findings overturn defaults I gave the DM earlier (Collin's watch on Mithbarakaz; Luwei not knowing Vase's uncle); the S32 prep was the source, so I carried its errors forward.
- 2026-11-16 (cycle step 5) — DM ruled on all five review points, turning three of my defaults into richer beats (Luwei testing Collin's honesty, feigning about Vase, a Cult of Night study as the Dawn hint). Prep final; cycle for S32 complete.
- 2026-11-23 (cycle step 1) — Launched the Steward for the S33 recap, Stage 1 (grounding and timeline from the released brief). No DM raw notes were provided; ran brief-only.
- 2026-11-23 (cycle step 1) — Stage 1 result used: three questions, no conflicts. DM overrode one default (include Luwei's garbled parting line), refined one (serpent stopped, not killed) and confirmed one with added context (the Aurum claim refers to Collin's first quest).
- 2026-11-23 (cycle step 1) — I flagged the draft's "sinkhole" as having no source in the vault; the DM said it is Luwei's nest at the centre of the island, shown only in his page art. Lore that lives only in images is invisible to text searches.
- 2026-11-23 (cycle step 2) — Steward Stage 3 result used: recap, Threads, Current State and charter log written, lint clean. It made one unrequested wording fix to the approved recap (Collin "said he would make no excuses"), which I surfaced to the DM.
- 2026-11-23 (cycle step 3) — All three stale-page edits approved. The DM also asked to publish Luwei's page; I found one visible leak (his kind of dragon) and the DM ruled it can be public. Steward continued for Stage 4.
- 2026-11-23 (cycle step 3) — Stage 4 written by the Steward (Luwei published, Mithbarakaz nephew line, trackers and Jade Fragment charter synced); lint clean. Steps 1 to 3 ticked.
- 2026-11-23 (cycle step 4) — Launched the Showrunner for the S34 arc and thread report, briefed with the S33 outcomes and the DM rulings from this cycle.
- 2026-11-23 (cycle step 4) — Showrunner report used. It flagged three stale tracker rows (H-001, H-008, I-008), which I fixed directly, and found both charters slightly out of date.
- 2026-11-23 (cycle step 4) — On the DM's request, the Showrunner drafted light updates to both charters through S33; result used in full, and I applied them directly (lint clean).
- 2026-11-23 (cycle step 5) — Prep for S34 opened. Showrunner not relaunched (its step 4 report was passed in). Loremaster launched for a lore brief on the audience at Luwei's home, the people in play, the hooks due and the Design Library. Working file created.
- 2026-11-23 (cycle step 5) — DM accepted my recommendation on the trial's stakes without changes ("good with what you are suggesting"); a stated default would have done.
- 2026-11-23 (cycle step 5) — DM said the grove serpent's fate doesn't matter and shouldn't be tracked. The Steward had made it a thread row (T-037) and I had carried it into the report and prep. Removed it from Threads, Current State and the charter.
- 2026-11-23 (cycle step 5) — DM corrected me: Luwei does not hold the Ledger. The charter already said "a demand for the Ledger"; I had defaulted to Luwei handing over pages. Logged as C-006.
- 2026-11-23 (cycle step 5) — S34 prep compiled. Continuity Auditor (locked draft) and Showrunner (fit check, continued from step 4) launched together, once.
- 2026-11-23 (cycle step 5) — Auditor and Showrunner results used. Applied 17 fixes that needed no new decisions (both reviewers found Twilight and Vaxen thin, and both flagged the aboleth lock and the number of egg hints). Four points need the DM's ruling.
- 2026-11-23 (cycle step 5) — DM ruled on the four review points (Alexandra unconscious; the egg stirring; the overheard-talk detail cut; the aboleth not the Eldest). Prep final; cycle for S33 complete.
- 2026-11-23 (after cycle) — Four hidden-block page updates written as approved. The no-single-Mole ruling (author Otto Aurum) locked on the DM's clearance; Threads T-009, Current State and the minor-arc charter's lock reworded.
- 2026-11-30 (cycle step 1) — Launched the Steward for the S34 recap, Stage 1, working from the released brief only (no pasted DM notes).
- 2026-11-30 (cycle step 1) — Steward Stage 1 returned: 11 assumptions, 6 questions, full timeline. It read the whole line set because the brief's timeline started about 15 minutes in and missed beats. Result used; relaying in chunks.
- 2026-11-30 (cycle step 1) — DM answered the first three Stage 1 questions; none took the default. Collin's hair and eyes: Luwei gave the disguise back as a sign he is satisfied. The ring: Vase still has it. Harmony Engines: a separate remark from showing the ring.
- 2026-11-30 (cycle step 1) — DM made Collin's disguise visible (the players worked it out) and confirmed the party knew Luwei meant the ring. Questions 4 to 6 took their defaults. Steward continued to Stage 2 while the DM reviews the timeline, to save a round.
- 2026-11-30 (cycle step 1) — Steward Stage 2 draft returned: 12 scenes in 4 chunks, self-checked for quotes, numbers and mechanics. Wikilinks checked in main: every target exists or is an established name. Relaying in chunks.
- 2026-11-30 (cycle step 1) — DM approved the S34 recap after four chunks. The four wording defaults I flagged were all taken (confession wording, Mithbarakaz and the peace, two DM asides cut). Steward continued to Stage 3.
- 2026-11-30 (cycle step 2) — Steward Stage 3 wrote the S34 recap, Threads, Current State and the charter's log line, and linted them clean. It proposed two stale-page edits (Alexandra, Luwei) and asked the DM to confirm the Green Thunder day count. Result used.
- 2026-11-30 (cycle step 3) — DM approved both stale-page edits (Alexandra, Luwei) as proposed; Steward wrote them and linted clean. Unasked, it also moved P-013 from Owed to Done; flagged to the DM.
- 2026-11-30 (cycle step 4) — Launched the Showrunner for the S35 arc and thread report.
- 2026-11-30 (cycle step 4) — Showrunner report returned and was used: the Jade Fragment adventure has ended, a Silver Moon charter is needed, and the minor-arc charter is out of date. Saved to the prep folder so the DM can start step 5 in a fresh session.
- 2026-11-30 (cycle step 4) — DM took all three charter defaults (the interrogation counts as the trial; Windmill Island stays later and depends on Vase's player; what the ledger shows is left open). Continued the Showrunner to draft the Silver Moon charter and the two charter updates, since it had just read those files.
- 2026-11-30 (cycle step 4) — Showrunner charter drafts used as returned: Jade Fragment charter closed, minor-arc charter updated, Silver Moon charter written as a draft with 8 open DM decisions.
- 2026-11-30 · cycle step 5 (prep S35): launched Loremaster for location/NPC brief (Silver Moon, armistice, Lancaster, Vase, Vaxen); Showrunner skipped, step-4 report reused. Result used: folded into the prep working file.
- 2026-11-30 · cycle step 5 (prep S35): DM answered 'armistice meeting in S35?' with the stated default (later session).
- 2026-11-30 · cycle step 5 (prep S35): launched Continuity Auditor (locked-draft check) and Showrunner (fit check) on the compiled prep, per prep skill. Result used: fixes applied, questions raised. Auditor caught me treating Collin's Silver Moon trips as private though said at the table in S32 (C-004 pattern).
- 2026-11-30 · cycle step 5 (prep S35): DM took the stated defaults on four of five post-check questions (mole deflection, Otis beat, Vase buy-in, servant not the emissary); overrode Lancaster (he disappears on the island, not at dinner).

## Round 2 audit: DM preferences (2026-12-06)
- Chunks of 3 to 5 are the DM's preference for ALL review (recaps, diffs, questions, findings), not just recaps; easier to read, digest and correct.
- Gaps in permanent lore: name the gap, ask the open question, offer 2 to 3 clearly labelled options; nothing reaches the vault without the DM's choice.
- Charters, scorecard lines and the Showrunner exist for Claude: the DM relies on Claude to keep arcs on track, keep every plate spinning, and set up and pay off the story. Not to be cut.
- Trivial player-facing fixes (broken link, vault-matching spelling) may be written directly but must be surfaced to the DM afterwards. Git diffs are too large to review well, so the in-chat report of changes is the real review.
- No new uses needed; the current set covers everything.
- Round 2 changes applied 2026-12-06: main conversation writes recaps, lore pages and recipes (Worldsmith retired; Loremaster and Steward optional, Steward on Opus); lore gaps answered with 2 to 3 labelled options; prep review split (Auditor: canon, leaks, naming; Showrunner: arcs, threads, PC beats; Showrunner effort high); chunks, change report and trivial-fix rules stated once in CLAUDE.md; main conversation owns Corrections.md; Current State slimmed to pointers. To watch in the S35 cycle: does the recap read well from Opus, do chunks and change reports work, does anything get dropped from the slimmer digest.
- 2026-12-07 · /cycle 35 step 1 (recap questions): DM took the defaults on the eye's price and Vase's gift, both clear in the audio; a single-source item that is plainly heard needs no question. Mithbarakaz's half-remembered aboleths were an unnecessary question (a character groping for names is colour).
- 2026-12-07 · /cycle 35 step 1 (recap draft): DM cut a DM-to-Vase aside (mining beyond the Silvered Peaks) that the timeline had listed as a party-heard scene beat; the timeline subagent should mark DM lines addressed to one player as asides.
- 2026-12-07 · /cycle 35 step 5 (prep): DM asked to simplify after the Auditor's five open decisions were sent in one message: give one decision at a time, three options and a recommendation.
- 2026-12-13 · /cycle 36 start: I read a bare /cycle as "resume the open Session 35 cycle" and asked about S36 prep, but Session 36 had already been played; the DM corrected it to /cycle 36. When the open cycle's next session has a released brief, treat that session as played.
- 2026-12-13 · /cycle 36 step 1 (recap questions): DM corrected two timeline readings: Mithbarakaz called the Silver Moon a Lair (the sentient magical homes on [[Lairs]]), so "lair" in a brief should be checked against the vault's Lair concept before treating it as loose talk; and no one was hit by the second minecart (the scream and blood were table play, not fiction).
- 2026-12-13 · /cycle 36 step 5 (prep): DM took the defaults on the optional Twilight and Collin beats and on deferring K-001's count; DM chose the in-the-moment option (C) over the recommended rules change for the blade's compulsion.
- 2026-12-20 · /cycle 37 step 1 (recap draft): DM corrected the guards' "white flag": it was a figure of speech at the table, not a literal flag; they surrendered and fled. Figurative DM narration should be checked before being written as a literal event.
- 2026-12-20 · /cycle 37 step 5 (prep compile): the Auditor caught that my compiled Ledger handout dropped the DM-ruled "debt" excerpt, and that my option-B wording listed only dragonborn and kobolds where Mithbarakaz.md names duergar and dragon-touched gnomes too. Check compiled sections against the Decided lines item by item, and option text against the cited page.
