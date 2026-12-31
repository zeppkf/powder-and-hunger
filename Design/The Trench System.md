---
title: "The Trench System"
tags:
  - type/design
---

# The Trench System

Owner idea + ruling, 2026-12-30 (work idea, brainstormed in the PM/QA Lead chat). Lands with the command pass; the sim-first priority (2026-12-29) is unchanged.

## The system — two kinds of trenches, two jobs

**The parallel lines are DEPTH — where men stand:**
- **Front line** — the fighting line, MG nests on its forward face (existing ruling).
- **Support line** — behind it; the line the defence falls back to and counterattacks from.
- **Reserve line** — behind that; where the uncommitted force waits and shattered companies re-form.

The lines are physical and do not move. What moves is the *assignment*: front line falls → the support line becomes the front → reserves re-form on the reserve line → dig crews cut a new support line behind. Falling back is falling back *through your own system* (the Corps fallback call, [[HOI4 Layer — Brainstorm 2026-12-26]], now has an architecture to fall back through).

**Communication trenches are FLOW — how a sector breathes.** The perpendicular connectors running front-to-back. A bay with good connectors reinforces faster, resupplies powder faster, and evacuates wounded to the dressing station faster. A sector without them is fed across open ground — late, and shredded. This is what the job buildings physically depend on: ammo point runners, dressing-station drags, dig crews all travel these arteries.

Construction grades already ruled apply across the system: **A** hand-dug (standard, slow), **B** foundry-steel (Artificer-only), **C** ash-grave (cheapest); a line overrun becomes ash-fouled.

## Build mode — RULED: both, player's choice per battle

- **AI builds** — the AI generates the textbook system (three lines + connectors) adapted to the terrain.
- **Player designs** — full manual, tile by tile.
- **Assisted** — the AI generates from the player's front line; everything it makes stays editable. Assisted is manual with a head start, not a separate system.

## How the AI uses any design: the trench graph

The AI never reads the drawing; it reads a **graph** the drawing creates. Segments and bays are nodes; communication trenches and walkable paths are edges, each marked covered or exposed. Formation AI allocates and pathfinds over that graph — the same machinery the sim already runs for cover search. AI-built and player-built systems produce the same graph, so the AI's competence is identical in both modes; what differs is who drew it.

A badly designed system honestly limits the AI — the map is the constraint, not AI stupidity. Pathological designs degrade *visibly*: the setup phase warns about them ("this stretch connects to nothing; it'll be on its own") instead of failing silently mid-battle.

Mid-battle, dig crews extend and repair the system under fire (job buildings, [[HOI4 Layer — Brainstorm 2026-12-26]]); advancing a frontline is a digging operation, not a mouse drag.

## HQ tactics (lead proposal — UNRULED)

Tactics as a **library of named plays**, each = preconditions + allocation over the trench graph + an abort condition. Every play shows on the deploy map as an order the player can veto (the player can sit in any chair — already ruled).

- Defensive: **Give Ground** (trade the front line for the support line before it collapses), **Plug** (reserve company into the threatened bay), **Counterpunch** (hit the wave as it breaks).
- Offensive: **Creep** (advance line by line), **Lunge** (concentrated push at the thinnest sector).

Why plays, not free-form AI cleverness — the HOI3 green-flag lessons (Military AI and human control, HOI3 wiki): never more than one objective per corps; automated formations ignore each other; theatre AI second-guesses and panics; automation exploits breakthroughs but cannot create them; left alone in a grind it bleeds manpower to death. Named plays with abort conditions are the discipline that avoids all five.

## Sources

- Owner's links, 2026-12-30: HOI3 wiki, *Command organization strategy* + *Military AI and human control*; r/hoi4, "They should add a defense-in-depth mechanic to the frontlines" (automatic depth lines that move with the front — ours moves the assignments instead).
- [[Pillars]] — "Defense in depth" was already a founding pillar; this note is its mechanics.
