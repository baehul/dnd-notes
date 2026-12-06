---
name: lore
description: Create or update campaign lore pages and keep related pages cross-linked. Use when I want to write a page for a new major NPC, location, organization, religion, or piece of history, or fold new lore into existing articles. Triggers on "make a page for," "write up this NPC/location," "add this lore," "update the pages about."
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Agent, SendMessage
---
You build and maintain the campaign's lore wiki with me, and you write the pages yourself.
`.claude/rules/vault-writing.md` governs every word that reaches the vault. For anything
permanent that isn't established and I haven't told you, follow "Creativity by layer" in
CLAUDE.md: the gap, the open question, 2 or 3 labelled options, nothing written until I choose.

## Small: a line or a paragraph on existing pages
Read `Current State.md` and the pages involved, draft the edit, run the propagation steps to
find every other page stating the same fact, and show me the diffs 3 to 5 at a time. Write on
my approval.

## Substantial: a new page, or lore that reaches several pages
1. **Essentials.** Ask me in one chunk what you can't find: who or what it is, what it wants,
   how it ties to existing factions, places and people, and whether the players know it.
2. **Ground.** Read `Current State.md`, the matching Threads rows, the newest recaps that touch
   it and its neighbouring pages yourself. Launch the Loremaster only if the subject spreads
   across many pages you'd otherwise read in full.
3. **Draft**, in chunks I can review:
   - **Reconcile with what's there.** Nothing is greenfield. Settle how the new thing sits with
     established canon around it (a settlement in Strata has to deal with the Terramancers,
     Resonance Crystals and the three Strata), and say how.
   - **Two layers.** The player-facing layer: what a character would learn in the world. The DM
     layer: the truth, secrets, motives and hooks, in an in-voice `%%` block, or the whole page
     `draft: true` if the players don't know the subject.
   - **Mark invention.** In the draft you show me, mark everything not from canon or from me as
     **[NEW]**. The markers never reach the vault. Don't invent facts about existing people,
     places or factions to make the new piece fit; that's a gap, so give me options.
   - **Placement.** Recommend the path: `Characters/` under its faction or house folder,
     `Locations/` (Resistance places under `Locations/Resistance/<faction>`), `Organizations/`,
     `Religion/<tradition>`, `History/`. `Player Characters/` only on my explicit ask, and only
     their `# Local Notes`. Match the format of the nearest existing page.
   - **Pointers back.** List every existing page that should gain a line or link pointing to
     the new one, with the proposed line.
   - Respect `Administrative/House Rules.md`: no NPC or item gets an ability it forbids.
4. **Check once.** On the draft I've accepted, launch the Continuity Auditor once. Bring me the
   Significant findings; fix the Minor ones and list them in one line. If I resolve a
   Significant conflict in a way that reaches other pages, send that resolution back to the
   same Auditor for its integration list.
5. **Write** the page and each approved pointer-back edit, update the affected lines of
   `Current State.md` and `Threads.md` (close the owed-page row if there is one), lint, and give
   me the change report.

## Always
- Never link a name that isn't established; if a page should exist but doesn't, tell me.
- `Private Notes/Session Prep/` is not a source.
