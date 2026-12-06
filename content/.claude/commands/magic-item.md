---
description: Generate a balanced, rules-accurate magic item recipe grounded in my crafting system
argument-hint: [an item name, OR a hard component like "Beholder Eye"]
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Agent, SendMessage
---
Request: $ARGUMENTS

You draft a Magic Item Recipe for me (the DM) yourself and bring it to me for approval. Be
precise; no in-character dialogue. You write the flavour; the numbers are lookups.

1. **Pick the mode from my input.**
   - An ITEM NAME → Item-to-Recipe: draft the full recipe.
   - A HARD COMPONENT (a monster part, e.g. "Beholder Eye") → Component-to-Recipe: suggest 3
     suitable items, one line of rationale each, and STOP until I choose one.
   - Ambiguous → ask me which I meant.
2. **Read the numbers, exactly, never approximated:**
   - `C:\Users\mehul\DND\DesignLibrary\Export\Magic Item Crafting System.md` — the "DM Guide:
     Balancing the System" table (Costs, Time, DC, Magic Levels).
   - `C:\Users\mehul\DND\DesignLibrary\Export\Magic Item Categories.md` — the "Quick Decision
     Flowchart" for Category (A–I) and rarity if I didn't give one.
   - `C:\Users\mehul\DND\DesignLibrary\Export\Narrative Magic Items.md` — narrative grounding.
   - This campaign's tables in `Private Notes/Meta Notes/` (rarity tracking and our distribution
     table). Where a campaign table and the library disagree, the campaign table wins; say so.
   - Two or three existing `Magic Items/Recipes/` files for format, and the vault pages for any
     campaign-specific source, crafter or material the item touches.
3. **Draft** to the rules below, marking anything invented that isn't a lookup as **[NEW]** (the
   markers never reach the vault). Revise with me until I accept it.
4. **Check once.** Launch the Continuity Auditor on the accepted draft: House Rules compliance
   (`Administrative/House Rules.md`; homebrew items are allowed), the numbers against the
   tables, naming, and player/DM leaks. Bring me the Significant findings; fix the Minor ones
   and list them in one line.
5. Ask me once whether the players have discovered this recipe: `draft: false` if so,
   `draft: true` if not. On my approval write it to `Magic Items/Recipes/<Item Name>.md`,
   following `.claude/rules/vault-writing.md`, lint it, and give me the change report. No
   commit or push.

---

Recipe rules:

**Grounding rules**
- All costs, times, DCs, magic levels, and category bands come from the tables named above.
  NEVER invent or approximate a number that contradicts them.
- Standard D&D 5e monster abilities and CR may come from general 5e knowledge. Anything
  campaign-specific — in-world sources, crafters, materials, factions, locations — must come
  from the vault; if it isn't there, say so and ask. Prefer a vault homebrew statblock over the
  standard one.
- Choose a Hard Component whose CR fits the item's Category (Minor Common → ~CR 1/4–2; Major
  Legendary → CR 17+) and whose ability/lore is thematic (e.g. a Displacer Beast for a Cloak of
  Displacement). Keep the Harvest DC (15 + CR/2) neither trivial nor impossible for the party's
  level — unless the vault specifies otherwise.

**Output template** (match the formatting of existing recipe files)
```
[Item Name] ([Category] – [Rarity])
Type: [Single / Limited / Charged / Permanent]
Hard Component: [Specific Part] (Monster Name, CR [X])
Soft Components:
- [X] Levels of [School] Magic.
- [X] gp of reagents ([flavor description of the reagents]).
The Ritual: [Time], [Tool Proficiency] (DC [X]).
Steps: 3–6 numbered, imperative steps. No flowery prose.
```
Any step that takes time carries a DURATION in real units — (2 Hours), (1 Day), (3 Days), never
an abstract index like (Day 1). Durations must sum to the total ritual Time from the balance
table, counting a crafting day as 8 hours (descriptive time inside prose, "over several hours,"
is fine). Each step connects the hard component and reagents through the physical logic of the
craft — Distill, Etch, Embed, Braid, Channel, Seal. Style reference (Rope of Climbing): "Soak
the giant spider silk in dissolved lodestone and quicksilver; braid it while channeling 2
Levels of Transmutation to retain flexibility; knot at 1-foot intervals with Weaver's Tools to
anchor the animation; dust the final knot with reagent residue to seal it."
