# HOI3 OOB / Command Structure — Research (2026-12-30)

Status: RESEARCH / BRAINSTORM — not rulings. Sent by John from work 2026-12-30 (two forwarded emails to zeppy@muse.ai: "HOI3 OOB" screenshot + HOI3 Wiki "Command organization strategy"). Design stays parked until the AI sim line finishes (owner priority ruling 2026-12-29); this note is for the command pass when its turn comes.
Source screenshot: Soviet western-border HQ chain map (HOI3 command view) — saved at ~/workspace/muse-mail/attachments/1578577955334290/0-image.png

## What HOI3 does (sourced: HOI3 Wiki "Command structure"; Paradox forums)

- Chain: Division → Corps → Army → Army Group → Theatre. Max 5 subordinates per HQ (5^4 = 625 divisions under one theatre).
- Every HQ level's commander skill does a DIFFERENT job by level:
  - Division: +5% combat efficiency per skill level.
  - Corps: improves the chance of a reserve division entering combat.
  - Army: +1 organization per skill level (staying power).
  - Army Group: −5% supply consumption per skill level.
  - Theatre: −1% stacking/coordination penalty per skill level.
- Leader TRAITS cascade down the chain and halve at each level: Division 100%, Corps 50%, Army 25%, Army Group 12.5%, Theatre 6.25%. Placement of a good commander is therefore a real tradeoff: full strength on few men vs a fraction of it on thousands.
- HQs are PHYSICAL units on the map with a radio range. A unit out of its HQ's range gets a dotted red link line and fights worse. HQs are themselves weak in combat — they must stay near, not on, the front.
- Stance/aggression can be set at ANY HQ level; subordinates inherit from the nearest level above that has one set.
- Units can attach anywhere in the tree (skipping levels), but a skipped level's bonus is lost.
- Any HQ can be handed to the AI with an objective; the player can sit at any level.
- The known failure mode: OOB reorganization is famously the biggest chore in HOI3 ("one of the biggest time sinks... least enjoyable" — Black Ice LP); veterans delete the whole tree and rebuild. HOI4 removed/abstracted the system largely because of this burden.

## Against our ladder (Company 20 → Battalion 80 → Regiment 320 → Division ~1,300 → Corps ~5,000 → HQ)

Matches:
- Layered command with intent down / reports up and the player able to sit in any chair — already our ruled command design.
- Corps owning the reserve — HOI3's corps-level job (reserve entry) independently matches the role our Corps earned in the 2026-12-28 ruling (reserve / fallback / heavy pool).
- Stance inheritance matches our ruled stance idea (e.g. an HQ "no step back" order switching off survival reflexes below).

Differs:
- HOI3's layers exist to propagate stat bonuses and supply; ours exist to make decisions on different clocks (responsiveness costs size — already ruled).
- HOI3 divisions are the bottom (~10–15k men); our ladder goes three levels below Division (Regiment/Battalion/Company) because our Division is ~1,300. Our span is ×4 per level vs HOI3's ≤5 subordinates.
- HOI3 has no production; our chart is fed live by the city (production lands at Corps, allocated down — ruled 2026-12-28/29).

## Worth borrowing (lead's brainstorm, NOT ruled)

1. One job per level, HOI3-style: Bn = nerve/local counterattack; Regt = small-scale reserve feeding; Div = staying power; Corps = big reserve + fallback + heavy pool (already its ruled job). A level that can't name its one job doesn't earn its layer.
2. Trait cascade with halving: named commanders whose traits reach downward at diminishing strength. Cheap to simulate (per-formation multipliers). Gives the Training Camp a second product: officers (Training Camp already ruled to produce standard/special infantry outside conscription).
3. Physical HQs with range: distance from HQ taxes the decision clock (extends our "size costs responsiveness" rule). HQ overrun/killed → formation runs on last orders at a degraded clock until the city sends a replacement. Gives the swarm a command target.
4. Reattachment as the player's main mid-battle verb: move a battalion's box between divisions; skipping a level in an emergency attachment costs that level's benefit (HOI3's pricing).
5. The screenshot as a deploy-map lens: select a formation and its tree draws as lines (BF1-thin); a stretched/out-of-range link goes red/dotted.
6. Asymmetry for the swarm: cult gets a broken parody of the chart (Faithful have commanders, Rabble none); the HAND has no chart at all.

## The line not to cross

HOI3's chore: the player assembles the OOB by hand. Our chart must fill itself (production allocation + job-table refills are already automatic by ruling); the player only edits at the margins — commanders, attachments, stances. Import the structure, not the spreadsheet burden.

## Addendum — HOI4 "Frontline AI" mod (researched 2026-12-30, lead's follow-up)

Better Mechanics: Frontline AI | Updated (Steam Workshop id 2984937408; maintained fork of the classic Frontline AI mod). Read firsthand from its Workshop page. Status: research, not rulings.

Thesis, in the mod's own words: "Vanilla AI doesn't lose wars because of stats. It loses them because it can't think in fronts." The whole mod is define tuning + AI scripts — explicitly NO stat buffs, combat cheats, or hard-scripted outcomes. Difficulty comes from priorities.

What it makes the AI do:
- Judge each front on its own: aggressive where stronger, careful where outnumbered; worn-out divisions stop attacking; losing battles are called off early.
- Track states taken/lost per front; slipping fronts get reinforced; quiet fronts are held with less so decisive fronts get more.
- Rest and regroup after an offensive; a shrinking army stops optional offensives until it recovers; no feeding divisions into a pocket about to close; punish overextension.
- Prioritize primary fronts over side shows; defend ports/VPs/coasts with held-back reserves; weak divisions to garrison duty.
- Assign divisions by terrain suitability; low-supply theaters get lower priority.
- Known engine limit worth noting: stances are per enemy front, not per army group.

Mapping to Powder (brainstorm):
- The FRONT is the object our Division/Corps layers should think in — a formation owns a stretch of line and judges its local balance. Validates the layered design: smarts in the layers, soldier AI stays simple.
- "Slipping sectors get the reserves, quiet sectors get thinned" is a concrete allocation rule for the Corps reserve (its ruled job #1) instead of a vibe.
- "Call off losing fights early / don't feed a closing pocket" is the fallback trigger (Corps job #2): fall back to the secondary line while it's a withdrawal, not a rout.
- Held-back reserves for the critical points = a city/gate defense reserve that never commits to the line; weak companies to garrison duty at job buildings.
- Terrain-suitability assignment meets customizable companies: MG-heavy recipes to open-ground sectors, etc.
- The swarm mind should win the same way — by front priorities, not hidden buffs (our standing honesty standard for AI difficulty).
- Geometry differs: HOI4 fronts are province chains between two maneuvering armies; ours is a defensive arc + depth (line, secondary line, city) against waves. The doctrine transfers, the geometry doesn't.

## Open fork (asked John 2026-12-30, unanswered at filing)

Commanders as named individuals with traits the player assigns (HOI3-style) vs abstract officer quality per formation vs named only at Division/Corps and abstract below.
