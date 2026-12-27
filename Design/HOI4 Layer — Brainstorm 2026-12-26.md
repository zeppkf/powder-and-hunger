# The HOI4 Layer — Brainstorm (2026-12-26)

Written by Zeppy at John's request in the Dev Team Chat (2026-12-26 20:14 PT), sent to the PM/QA Lead chat the same evening at his order and filed here. NOT the work of a Lead Opus session or consult — no session was launched. Status: SCOPE ANSWERED by John 2026-12-26 21:38 PT — organization only. Company = the basic molecule; Battalion, Regiment, HQ = pure grouping layers; commanding through the groupings is a basic mechanic in the game. Stage 3 below (map-mode lenses + off-screen sectors) is SCRATCHED. Supply flow, templates, commanders, production (stages 2 and 4) are not in scope for now. Queued as its own pass after soldier-ai-4 (lead sequencing).

Related: [[Grand Strategy Zoom]]

---

⚡ Lead here. Verdict first: your HOI4 idea isn't a feature to bolt on — it's the missing top half of the game. Everything we've built so far (autonomous soldiers, suppression, supply carrying, the trench, the city 3 km behind it) is the bottom half: what happens inside one battle. HOI4 is the half that decides why that battle, with those men, fed by those trucks. Here's the brainstorm, piece by piece.

Your idea, as you stated it (Dec 23–24)
Grand strategy on top, individual men underneath. HQ = a group you build like a HOI4 general — companies assigned in, logistics trucks assigned inside the HQ, ladder running companies → battalions → brigades → divisions → HQ. Zoomed out: NATO symbols. Zoomed in: the symbols break down into real men who fight on their own — defilade, cover, hauling their own ammo — and you can grab a squad directly, then let it detach back to its HQ. All of it fed physically from the city. Nothing spawns at the front.

What HOI4 actually runs on — and what each piece becomes in Powder
- The frontline tool — this is the crown jewel. In HOI4 you draw a line, assign an army to it, and the AI distributes divisions along it, fills gaps, holds the shape. In Powder: you draw a frontline along your trench system, assign an HQ, and the HQ decides which companies sit where, who rests behind the line, who rotates in when a company breaks. You stop placing 1,000 men. You place a line and an intention, and the battalion in tonight's 1,000-vs-5,000 battle is just what one HQ's sector looks like when you zoom in.
- Battle plans and the planning bonus. HOI4 divisions get an attack bonus for sitting on a plan before executing. Our version is better because ours is physical: a drawn counterattack arrow doesn't give +20% — it means ammo pre-stocked at the FOB, mortars pre-ranged on that ground, a fallback trench dug behind. Preparation you can see. A plan you didn't prepare is just a line on the map and the men know it.
- Supply, No Step Back style. HOI4 supply flows capital → rail → hub → front, and the whole route is only as strong as its weakest link; starved divisions slow down, lose organisation, then stop fighting. We already own every piece of this: the city is the capital, the supply road is the railway, the trucks assigned inside the HQ are the motorisation level, the trench FOB is the supply hub. And our starvation sequence writes itself — first the ammo boxes stop arriving, then fire slows to conserve, then men abandon a position they can't shoot from. One cut road starves everything beyond it. That's not a stat, that's a scene.
- The division template designer. HOI4 lets you design what a division is. Ours: the company template. So many levy squads, so many guardsmen, an MG nest, a mortar team — and the city has to actually produce men and guns to fill it. An understrength company fights understrength, with gaps in its trench. After a bad night, your templates are skeletons until the city refills them. That's the most Powder sentence in this whole brainstorm.
- Production lines. HOI4 factories ramp up efficiency on a line and crash when you switch it. The city already has this in its blood — powder made slowly and badly, relic charge that only ever drains. Forge lines for powder, rifles, trucks, with the same rule: the city can make anything, just never everything, and switching costs you.
- Generals and traits. A HOI4 general earns traits from the fighting he does. Our HQ commanders are named men — a lord's son, a Chapel veteran, an Artificer — who earn things like Trench Rat or Powder Miser from what their sector survived. It gives the zoomed-out layer a face, which HOI4 players genuinely get attached to.
- Entrenchment and combat width. HOI4 units dig in the longer they sit, and only so many can fight on a frontage at once. Ours is literal: digging is animated, the trench deepens, and a sector can only hold so many men shoulder-to-shoulder — the rest are reserves behind the line, which is exactly where tomorrow's replacements come from.

The zoom ladder is the interface
HOI4's real trick isn't any one system, it's the map modes — same map, different lenses (the supply map mode is the famous one). Ours: one continuous map, and you toggle the lens. Supply (where's powder flowing, where's it starving), Cohesion (which companies are fresh, pinned, shattered), Swarm Pressure (where the hunger is massing). Zoom all the way out and you're a HOI4 player reading a front. Zoom in and the NATO block dissolves into 200 men who were there the whole time. No loading, no mode switch — that's the fantasy your screenshot described, and DOTS is what makes it physically possible.

What we do NOT steal
Provinces, diplomacy, politics, a world map, a 200-node research tree. HOI4 simulates a planet; we simulate one city's last stand. One map, one enemy, one road home. The moment it sprawls past that, it stops being Powder.

How it would stage, cheapest first
1. HQ as pure organisation — create HQ, assign companies and trucks, draw a frontline in the Unity battle we're already building. No new systems; it organises what exists.
2. Supply flow — road throughput, FOB stockpiles, real starvation.
3. Map-mode lenses + off-screen sectors — other stretches of the line resolved abstractly from their supply and templates, so the front is bigger than the one sector you're watching.
4. Commanders, templates, city production — the full loop.

Open question put to John (unanswered): is the HOI4 layer a command layer inside the one big last-stand battle, or a campaign around the battles (multiple sectors, days passing, the city producing between assaults)? Options shown were: inside the battle / campaign around the battles / both, staged.

---

## Addendum 2026-12-26 21:40 PT — John: an AI at HQ, regiment and battalion. Zeppy's structure proposal (awaiting his ruling)

One rule for all three layers: **intent flows down, reports flow up, and every layer thinks on its own clock.**

- **Battalion AI — the fighter.** Thinks in companies, re-decides every few seconds. Assigns each company its stretch of trench, rotates a spent company out for its reserve, calls the local charge, pulls a company back to the next line when its stretch collapses. Its vocabulary is small and physical: hold this stretch, relieve that company, charge now, fall back to line two.
- **Regiment AI — the coordinator.** Thinks in battalions, re-decides every half-minute or so. Gives each battalion a sector and a job (hold / main effort / reserve), shifts a battalion sideways to plug a gap, sequences the fight — one battalion pins, another assaults. It never touches a company directly; it moves battalions and trusts their AIs.
- **HQ AI — the battle-reader.** Thinks in regiments, re-decides every few minutes or on a shock (a company shatters, a sector falls). Owns what no regiment owns: the reserve regiment, the mortars, the trucks, the FOB. Decides where the battle is bending, when to commit the reserve, when to spend the barrage, when the whole line falls back. The slowest clock and the biggest picture — and its picture is only as fresh as the reports that reached it, so its orders always lag reality a little. That lag is a feature: it's what real command feels like.
- **Companies stay molecules.** No fourth AI layer — a company executes through the soldier AI that already exists (cover, suppression, treatment). What a company sends UP is an aggregated report: strength, cohesion state (fresh / pinned / shattered), ammo state, contact. Those reports are the only thing the layers above ever see — the same numbers the NATO zoom shows the player.
- **Shocks interrupt clocks.** Any layer can be woken early by a catastrophe in its own house; otherwise it sleeps between decisions. Keeps the command AI nearly free next to 6,000 soldiers, and stops order-thrash — a layer that re-decides every second oscillates; one on a clock commits.
- **Authority rule:** a higher layer can override a lower one, but only on its own clock or a genuine shock. A lower layer always keeps its survival reflexes — a company being overrun falls back without waiting for permission. (An HQ stance like "no step back" can switch that reflex off — as a deliberate, visible order.)
- **The player sits in any chair.** The structure is identical whether an AI or the player holds a layer: play as HQ and the regiment/battalion AIs execute your intent; grab a battalion and the HQ AI works around you; grab a squad and everything above you is AI. The ENEMY runs the same ladder — their HQ AI is what makes 5,000 men attack as a brigade (pressure points, waves, a reserve) instead of a mob.
- **Build order: bottom-up.** Battalion AI first (it's the layer that owns charges, rotation and reserves at the scale we're already fighting), then regiment, then HQ. Each layer's orders are only as good as the layer below's ability to carry them out.

Grounding: Battleplan (Slitherine's WW2 RTS, built on this exact pattern) runs the same shape — regiment "translates intent, mostly autonomous", battalion the combat building block, company the smallest autonomous element.
