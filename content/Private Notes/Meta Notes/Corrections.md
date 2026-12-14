---
title: Corrections
tags:
  - corrections
draft: true
---
DM-only ledger of recurring lore/continuity mistakes and their corrections. This ledger
records the failure mode and points at canon — it never replaces canon; the linked page is
always the source of truth.

Owned by the **main conversation** (only writer; the rules are under "Log corrections" in
`.claude/CLAUDE.md`): dedupes on a new correction (increments an existing entry rather than
duplicating), promotes an entry into `CLAUDE.md`'s "Active corrections" list at 2 occurrences
or immediately at `severity: high`, and retires an entry to `resolved` (and removes it from the
Active list) on the DM's say-so. Consulted by the **Continuity Auditor** (flags repeats as
must-fix RECURRENCE) and the **Loremaster** when it runs.

Entry format:

```
## C-NNN: <short title>
- **Status:** watch | active | resolved
- **Severity:** high  (omit if not high)
- **Occurrences:** <count> (<dates>)
- **The mistake:** <the incorrect understanding that was produced>
- **The correction:** <the DM's clarification / the correct understanding>
- **Canonical source:** [[<vault page>]]
- **Scope:** <tags reused from the affected canon page(s)>
```

## C-001: %% DM-only block boundary discipline (read and write direction)
- **Status:** active
- **Severity:** high
- **Occurrences:** 2 (2026-09-20, 2026-09-20)
- **The mistake:** Two related failures of the same discipline. (1) READ DIRECTION: during a canon retrieval pass on Lady Alexandra Aurum, text inside a `%%` DM-only comment block in [[Collin McCambridge]] was classified as visible, player-facing text. Specifically, the "# Family" section and its description of Alexandra Aurum (powerful abjurer, lacking in combat capabilities, forced into becoming the family's scion of the church) were reported as player knowledge. Caught before any content was published — no leak occurred. (2) WRITE DIRECTION: while drafting [[Lady Alexandra Aurum]], DM-only details sourced from a `%%` block — specifically her birth order ("seventh child") and her mother's name (Baroness Adelaide Aurum) — were placed into the page's VISIBLE body instead of inside its `%%` block. Caught by the Continuity Auditor gate before the Steward wrote the page; no leak occurred.
- **The correction:** The `%%` markers in [[Collin McCambridge]] sit at lines 32 and 82 (line numbers may drift if the page is edited — the file itself is the source of truth). Everything between them — the entire Backstory section, the Family list, and Alexandra's description — is DM-only; the party does not know any of it. Verified by `grep -n '^%%'`. General rule (read direction): before classifying ANY vault text as player-facing, verify the enclosing `%%` open/close pairs by line number — never judge from section headings or surrounding context, since a single `%%` block can span many headings. Note also that `%%` appears inline mid-sentence in some files (e.g. lines 18 and 28 of [[Collin McCambridge]]), so a naive count of `%%` occurrences is not sufficient — check position and pairing. General rule (write direction): when drafting a new page, every fact must be traced to a player-facing source before it goes into visible text. A fact whose ONLY source is inside a `%%` block (in any file, including the page being drafted) stays inside a `%%` block on the new page too — it does not migrate to visible prose just because the new page's visible section discusses related, genuinely public material. Applies especially to the **Loremaster** and **Continuity Auditor**, who consult this ledger, and to the **Worldsmith** and **Steward** when drafting/writing new pages.
- **Canonical source:** [[Collin McCambridge]], [[Lady Alexandra Aurum]]
- **Scope:** player-character, collin-mccambridge, house-aurum

## C-002: %% on Player Character pages is player-private, not DM-only
- **Status:** watch
- **Occurrences:** 1 (2026-09-26)
- **The mistake:** During a vault sweep, `%%` blocks on `Player Characters/` pages were treated as DM-only secrets. A `%%` line on [[Vase the Fragile]] (the GSC silver-mining operation on Silver Moon) was reported as visible to all players, when it is hidden from the public site and from the other players.
- **The correction:** Player Character pages sync from the players' Google Docs. There, `%%` marks the player's private background: hidden from the public site and from the other players, visible to the DM, and known to that player. Only the final `# Local Notes` block is the DM's own notes. Never edit player-authored text; the sync owns it. `CLAUDE.md` now states this rule.
- **Canonical source:** [[Google Doc Formatting For Campaign Wiki]]
- **Scope:** player-character, google-doc-sync

## C-003: Collin's identity as Eobard Aurum is known to the party
- **Status:** active
- **Severity:** high
- **Occurrences:** 2+ (earlier occurrences not logged; 2026-11-16)
- **The mistake:** Collin McCambridge being Lord Eobard Aurum was treated as a secret or a "cover identity" the party doesn't know. Sourced from stale text: the visible "(Deceased)" on [[Lord Eobard Aurum]] and the Session 19 recap's "the steward story is a cover," read without the later sessions.
- **The correction:** Collin told the party he is Eobard Aurum in Session 28, and Alexandra called him Eobard. From Session 30 the party takes it as fact (DM ruling). In Session 31 he gave his full name, Lord Eobard Lucidean Aurum. The party and Alexandra know; the wider world still believes Eobard died. General rule: an entity page's status line, or an early recap, can be stale. Before stating any character's identity, status or what the party knows, read the matching Threads.md row and the newest Session Notes first.
- **Canonical source:** [[Session 28 Notes]], [[Session 30 Notes]], [[Session 31 Notes]]; Threads.md T-003
- **Scope:** player-character, collin-mccambridge, house-aurum

## C-004: Long-known facts treated as new, secret or unsettled
- **Status:** active
- **Occurrences:** 3 (2026-10-19, 2026-10-19, 2026-10-19; backfilled 2026-11-16 from session transcripts, not logged at the time)
- **The mistake:** Facts the party has known for many sessions were presented to the DM as new reveals or as open questions. Three instances in one sitting: [[Dawn]] being Twilight's wife was treated as new information; two points about [[Professor Sylas Thistlethorn|Sylas]] and [[Mulvin Thistlethorn|Mulvin]] were raised as unclear when the players already understood them; and see C-005. Same root as C-003: reading one page or one early recap without the later sessions.
- **The correction:** Dawn has been known as Twilight's wife for a long time; it is not a reveal. General rule: before calling anything new, secret, or unclear to the players, read `Private Notes/Planning/Current State.md` and the matching Threads row. If the digest lists it as known to the party, it is settled; do not ask about it.
- **Canonical source:** `Private Notes/Planning/Current State.md`; [[Twilight Emberrest]]
- **Scope:** player-knowledge, twilight-emberrest, sylas, mulvin

## C-005: Cole and Callum McCambridge, which is the father figure
- **Status:** watch
- **Occurrences:** 1 (2026-10-19; backfilled 2026-11-16)
- **The mistake:** The roles of Cole and Callum McCambridge in Collin's life were misread, and the DM had to point back to Collin's page.
- **The correction:** As Collin told it in Session 30: Cole was his steward, Callum's father, and the man Collin regards as his father figure; Callum and Cole were more family to him than his blood family, and his father killed them both. Recorded as said by Collin.
- **Canonical source:** [[Session 30 Notes]]; [[Collin McCambridge]]; Threads.md T-003
- **Scope:** player-character, collin-mccambridge

## C-006: Who holds Mithbarakaz's Ledger
- **Status:** watch
- **Occurrences:** 1 (2026-11-23)
- **The mistake:** In Session 34 prep, the Ledger was planned as something Luwei holds and hands to the party ("a few pages"), and as Luwei's leverage for the aboleth money.
- **The correction:** Luwei does not have the Ledger. His term is a demand that the party obtain it (Mithbarakaz's own accounts). He hints that the aboleth's favour needs Mithbarakaz's help and an outrageous sum, which may take extra motivation such as blackmail.
- **Canonical source:** Adventure - The Jade Fragment.md ("a demand for the Ledger"); Threads.md T-017
- **Scope:** mithbarakaz, luwei, resistance

## C-007: The party has six PCs, not five
- **Status:** watch
- **Occurrences:** 1 (2026-12-06)
- **The mistake:** The `glossary` skill told the transcription word lists to cover "the five PCs", so a master-glossary refresh could have left one player character out.
- **The correction:** There are six PCs: Collin McCambridge, Twilight Emberrest, Cletus Ironplow, Vase the Fragile, Otis Thulu and Vaxen the Unkillable.
- **Canonical source:** `Private Notes/Planning/Current State.md` (Player characters)
- **Scope:** player-character, glossary

## C-008: A DM aside to one player is not something the party learned
- **Status:** watch
- **Occurrences:** 1 (2026-12-07)
- **The mistake:** The Session 35 recap draft put into the visible text what the DM told Vase's player directly (that Vase knows of less-known mining beyond the Silvered Peaks), as if the party had heard it.
- **The correction:** A DM line addressed to one player about what their character knows is a private aside: canon, but kept out of the visible recap and recorded in the recap's `%%` block and in `Threads.md` with who knows. Check the transcript line's speaker and addressee before putting knowledge into the visible text.
- **Canonical source:** CLAUDE.md ("Player knowledge vs. DM knowledge"); DM ruling 2026-12-07
- **Scope:** recaps, transcripts, player-knowledge
