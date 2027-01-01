# The HOI4 Layer — Brainstorm (2026-12-26)

Written by Zeppy at John's request in the Dev Team Chat (2026-12-26 20:14 PT), sent to the PM/QA Lead chat the same evening at his order and filed here. NOT the work of a Lead Opus session or consult — no session was launched. Status: SCOPE ANSWERED by John 2026-12-26 21:38 PT — organization only. Company = the basic molecule; Battalion, Regiment, HQ = pure grouping layers; commanding through the groupings is a basic mechanic in the game. Stage 3 below (map-mode lenses + off-screen sectors) is SCRATCHED. Supply flow, templates, commanders, production (stages 2 and 4) are not in scope for now. Queued as its own pass after soldier-ai-4 (lead sequencing).

**UPDATED by the owner 2026-12-28 — see the addendum at the bottom of this note.** The game shape is now an autobattler tower defense against endless hordes; production runs DURING the battle; companies are customizable at 20 men max; the org ladder is rescaled and gains a CORPS layer. The Dec 26 "production/templates not in scope" ruling is superseded for the in-battle forms of both.

**UPDATED 2026-12-30 — see the addendum at the very bottom.** HOI3 OOB research + the HOI4 Frontline AI mod's doctrine filed as command-pass reference; the trench system got its own note ([[The Trench System]]). The Dec 23 note *Grand Strategy Zoom* was removed as superseded the same day (its chain ran through brigades, which no longer exist; its live content — everything from the city, setup phase, NATO zoom, supply lines — is carried by [[The City — Your Base]], this note, and [[UI Direction — BF1 Reference]]).

Related: [[The Trench System]] · [[The City — Your Base]]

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

**SUPERSEDED in part by the owner, 2026-12-26 21:45 PT:** John added two layers — a DIVISION AI (between HQ and regiment: thinks in regiments, owns a sector of the front, coordinates its regiments as a regiment coordinates battalions; HQ becomes the true top — divisions, the army reserve, and the whole-battle calls) and a COMPANY AI (below battalion: it decides what each individual soldier does — who takes which cover, who is on the firing step, who carries, who drags, who fires — and coordinates the men inside the company). The ladder is now HQ > Division > Regiment > Battalion > Company > the man. Lead's integration of the company layer: the company AI assigns and coordinates on its clock; the soldier AI keeps moment-to-moment survival and fighting (aim, suppression response, treatment, melee). Assignment from above, autonomy in execution — a company AI that puppets every action would kill the per-man character the game is built on, and would cost more than it buys.
- **Shocks interrupt clocks.** Any layer can be woken early by a catastrophe in its own house; otherwise it sleeps between decisions. Keeps the command AI nearly free next to 6,000 soldiers, and stops order-thrash — a layer that re-decides every second oscillates; one on a clock commits.
- **Authority rule:** a higher layer can override a lower one, but only on its own clock or a genuine shock. A lower layer always keeps its survival reflexes — a company being overrun falls back without waiting for permission. (An HQ stance like "no step back" can switch that reflex off — as a deliberate, visible order.)
- **The player sits in any chair.** The structure is identical whether an AI or the player holds a layer: play as HQ and the regiment/battalion AIs execute your intent; grab a battalion and the HQ AI works around you; grab a squad and everything above you is AI. The ENEMY runs the same ladder — their HQ AI is what makes 5,000 men attack as a brigade (pressure points, waves, a reserve) instead of a mob.
- **Build order: bottom-up.** Battalion AI first (it's the layer that owns charges, rotation and reserves at the scale we're already fighting), then regiment, then HQ. Each layer's orders are only as good as the layer below's ability to carry them out.

Grounding: Battleplan (Slitherine's WW2 RTS, built on this exact pattern) runs the same shape — regiment "translates intent, mostly autonomous", battalion the combat building block, company the smallest autonomous element.

## Addendum 2026-12-26 23:00 PT — HQ capacity + org sizes (responsiveness APPROVED by John)

- John approved the responsiveness mechanism: an HQ's size costs responsiveness (staler reports, slower decision clock) instead of a hard cap. HQ capacity = affordability only (HOI4-general-style, ruled 22:56 PT).
- Org sizes — JOHN'S PROPOSAL, locked with one adjustment 2026-12-26 23:02 PT: Company max 100 men; Battalion max 500; Regiment max **2,000** (John lowered it from his proposed 5,000); Division max 10,000; HQ uncapped (affordability + responsiveness). Final spans: 5 companies per battalion, 4 battalions per regiment, 5 regiments per division.
- Lead's read (sent to John same evening): the numbers work AS-IS because the responsiveness rule is also the span-of-control governor at every level. Battalion = 5 companies (ideal span). Regiment at max = up to 10 battalions (wide — real regiments run 2–5 battalions; a 5,000-man "regiment" is a real-world brigade's weight, and Powder has no brigade tier, so the regiment absorbs it) — responsiveness prices the width, so standard regiments will settle near 3–4 battalions in practice without a rule forcing it. Division = 2 full regiments or several lean ones. No squad layer: the company AI assigns men directly and can form ad-hoc groups; a formal squad tier adds a sixth AI for nothing.
- Coherence check against the 2026-12-26 battle: the 1,000 defenders = 2 battalions (10 companies); the 5,000 attackers = exactly one full-strength regiment. Division vs division = 20,000 men total — the DOTS graduation figure already quoted to John.

---

## Addendum 2026-12-28 — Game shape, production, job buildings, rescaled ladder + Corps (OWNER RULINGS)

Source: John's work emails (19:58 + 21:42 PT) and the PM/QA Lead brainstorm that followed, 2026-12-28 23:29–23:47 PT. Full rulings in [[Decisions Log]].

### The game shape
Powder and Hunger is an **autobattler tower defense**: the player sets up the defence and runs the city's production while the battle fights itself, against **endless hordes**. The player's hands are the setup, the production spend, the frontlines, and the few heavy command calls — not the moment-to-moment fighting (that was always the soldier AI's). The HQ-vs-HQ 30,000-man battle survives as a **sim stress test / benchmark**, not as the game's shape.

### Production — during the battle
The Dec 26 brainstorm's stages 2 and 4 return, but as **in-battle** mechanics, not a campaign layer (John, asked directly: "production should be while in the battle"). The city pays a live income and the player spends it under fire: replacement drafts to bleeding companies, a fresh company marched in, steel for trench works and repairs, shells for the mortars. **Resource model updated 2026-12-29:** the income is three resources — **Metal, Men, Powder** — produced by the city-as-base (Mine / Conscription Center / Factory, all expandable, expansion visible in the city's look); see [[The City — Your Base]]. Production output lands at Corps (see below) and is allocated down. The quartermaster-under-fire loop is the game's economy; there is no between-battles factory screen in this shape.

### Companies are customizable — 20 men max
The template idea returns at company level (John: "it would be cool if we can customize it"). The player designs the **company recipe** — how many guardsmen, levies, MG crews, mortar teams — and production must actually build it; an understrength company fights understrength. **Company max is 20 men** (was 100). At 20 a company is a platoon in feel: small enough to know its face, and its job table (below) refills fast.

### Job areas = buildings with jobs
From John's email: the RimWorld / Prison Architect pattern — assign use by placing job areas on buildings/areas, or let them be created automatically. Owner refinement in the brainstorm: these are **buildings the player builds, which have jobs available in them** ("job areas" stays as the working name). A building can be built (costs production), damaged, overrun, and repaired. **MG nests, trench lines and the HQ spawn automatically**; the rest are built. Seven approved types:

- **MG nest** — crew of 3. (Auto-spawns with the trench.)
- **Mortar pit** — crew + a runner hauling shells from the ammo point.
- **Ammo point** — at the trench post; runners carry shells/bullets forward to the line.
- **Dressing station** — in a dugout; tenders are posted here and the wounded are dragged here. This is what turns drag-and-tend from an errand individual men invent into a system; like Prison Architect rooms, it has requirements (stretchers/space in the zone) to function.
- **Observation post** — one spotter; ranges the mortars and feeds warnings up the chain.
- **Dig crew** — extends and repairs trenches; the only job that works *between* positions. When a frontline is ordered forward, the dig crews extend the trench toward it under fire — advancing is a logistics operation, not a mouse drag.
- **Trench post** — the supply node itself; a small staff keeps it running.

Frontlines are drawn HOI4-style and assigned to formations; the trench system is built under the line, and the buildings' job tables are how the company AI's assignments become *places*. Casualties pull replacements from the company's reserve in priority order — MG crew first, then the line, then runners — and refill speed is where the responsiveness rule becomes visible: companies refill fast, battalions slowly.

### The ladder, rescaled — and a Corps layer
Owner's reason, in substance: with the old sizes a big defence fields "only two or three divisions max," and that *sounds wrong* — more divisions on the field let the player feel like a field commander even with fewer men. Lead's mechanism note, accepted in the discussion: **the commander feel comes from formation count, not headcount per label** — nobody counts the men inside a division symbol; and performance is governed by total men in contact (~15,000 wall), not by how men are grouped. Cutting company size alone buys no performance; the wave-defence shape is what bounds totals (your army is what production has built so far).

**New ladder (supersedes the 2026-12-26 23:02 sizes):**

| Layer | Max men | Span |
|---|---|---|
| Company | 20 | — |
| Battalion | 80 | 4 companies |
| Regiment | 320 | 4 battalions |
| Division | ~1,300 | 4 regiments |
| **Corps** | ~5,000 | 4 divisions |
| HQ / Army | uncapped | affordability + responsiveness |

A mid-game defence of ~5,000 men is therefore **4 divisions, 16 regiments, 62 battalions, 250 companies** — an army on the NATO zoom, individual men in the trench zoom. The horde's formations need not be as neat; their divisions can be bigger, sloppier masses.

**What the Corps AI does** (a layer earns its place only by owning decisions no lower layer can make — John's question, answered and approved):
1. **The reserve.** Divisions commit everything to their own sector; Corps holds the uncommitted force and decides where it goes when a sector cracks.
2. **Fallback.** Corps sees the whole corps front and owns the call to pull a division back to the secondary line and re-draw sector widths — bending the line instead of breaking it. A division AI cannot make that call about itself.
3. **The heavy pool.** Artillery, foundry steel and shell stock are Corps property, allocated to the division making the main stand; production output lands at Corps before it is divided.

Where the player sits in the Corps chair, those three calls are the player's — in an autobattler the player wants few, heavy decisions, and these are they. The command ladder is now **HQ > Corps > Division > Regiment > Battalion > Company > the man**, each layer on its own clock, intent down / reports up, shocks interrupt, as established in the addenda above. The enemy runs the same ladder.

**Downstream flag (lead):** the soldier-ai-4 brief's S6 gate numbers were written against 10,000-man divisions; they get re-read under this ladder when reached. For game purposes the div-vs-div 60 fps target now binds at ~1,300 a side, with the horde supplying mass; the 30,000-man figure remains the stress-test ceiling.

---

## Addendum 2026-12-30 — HOI3 OOB research + Frontline AI doctrine (owner-reviewed)

Owner sent the HOI3 material from work and reviewed the lead's research the same night; filed here as command-pass reference. Design stays parked behind the sim line (2026-12-29 priority).

### What HOI3's command structure actually does (HOI3 wiki, *Command structure* + *Command organization strategy*)

- Chain: Division → Corps → Army → Army Group → Theatre, max 5 subordinates per HQ. Every level's commander skill does a **different job**: division = combat efficiency, corps = reserve entry, army = organization, army group = supply consumption, theatre = coordination/stacking. The pattern worth stealing: **a layer earns its existence by owning one job** — the same test our Corps passed (reserve / fallback / heavy pool).
- **Traits cascade down and halve per level** (division 100%, corps 50%, army 25%, army group 12.5%, theatre 6.25%). Commander placement is therefore a real tradeoff: full strength on few men, or a fraction of it on thousands.
- **HQs are physical units with a radio range.** Out of range = the link degrades and the formation fights worse; HQs are themselves weak in combat. Our version of the same teeth: distance from HQ taxes the decision clock (extends the responsiveness rule), and an overrun HQ leaves its formation on its last orders until the city sends a replacement.
- **Stance inherits downward** from the nearest level that has one set — the mechanic under our ruled stance orders (e.g. "no step back").
- **Reorganization has a cost:** changing a divisional leader halves the unit's organization. Our analog: reattaching formations mid-battle shouldn't be free — friction is what makes the chart a commitment.
- **Green-flag AI lessons** (*Military AI and human control*): ≤1 objective per corps or the AI confuses itself; automated formations ignore each other; a higher AI second-guesses and can panic; automation exploits breakthroughs but can't create them; unattended in a grind it bleeds manpower. Filed again under [[The Trench System]] (why tactics are named plays with abort conditions).
- **The warning:** HOI3's hand-built OOB is famously the worst chore in the game, and HOI4 deleted it for that reason. Our chart fills itself (production lands at Corps, job tables refill automatically); the player edits at the margins — commanders, attachments, stances — and never assembles it by hand.

**Open question (owner's to call when the command pass is briefed):** commanders as named individuals with traits (HOI3-style) vs abstract officer quality per formation vs named only at Division/Corps.

### Frontline AI (HOI4 mod) — the doctrine is a tuning table, plus a thin brain

Teardown of the mod's 2017 ancestor: the whole mod is **31 define overrides + 6 strategy plans** — no new AI code. "Thinking in fronts" is the engine's assignment math re-weighted: main-enemy front 20 (vanilla 10), easy fronts under-fed, 20% of a front pinned as holders, bad combats re-evaluated after 3 hours, plans below 0.2 value never execute, anti-crowding 50, terrain weight 20, supply weight 15.5, offensives as hard precondition gates.

**The current fork (retrieved 2026-12-30 via the owner's PC, verified byte-for-byte: 1,214,163 bytes, sha256 9e854717…)** is a bigger animal: **434 defines actually changed** (scope now reaches research, production, deployment, advisor hiring), **56 strategy plans** in five themed files (frontline management, operational art — pursuit windows, salient pincers, encirclement cuts, economy of force, crisis holds — microscripts, air, naval), and machinery the ancestor didn't have: scripted triggers/effects forming a **weekly "brain"** that tracks per-front balance, salient/pocket state and crisis flags; dynamic modifiers; game rules. Two lessons survive the growth:

- **The ancestor's signature lever was reverted.** Main-enemy front weight is back to vanilla (4.0); garrison fraction fell 0.2 → 0.1. What *rose*: entrenchment weight (5.0 vs vanilla 2.0), terrain suitability (20; specialists to their terrain 50, wrong-terrain assignments −20), and the abort levers stayed (cancel a losing combat at 1.4 disadvantage after 36 h). Eight years of iteration moved the design from "feed the main front harder" to "assign the right men to the right ground, dig them in, and quit losing fights early."
- **A documented reversal:** versions 4–11 ran whole-war posture ladders; v12 *deleted* them because whole-army ratios "made every army group act the same." The fork now retunes per-front logic and keeps its own plans only for rests, crises and pocket-killing. **Per-sector judgment, not whole-army posture** — the same shape as our layers thinking on their own clocks with local reports.

**The lesson for our layers:** a Division/Corps AI is a tuning table of priorities, thresholds and abort rules over dumb unit AI, plus a thin state-tracking layer (front balance, pockets, crises) that decides which named play is live — cheap to build, and the design work is choosing and playtesting the numbers (expect drift; the mod's did). This is the implementation shape for the plays in [[The Trench System]] and for the Corps reserve/fallback calls above. Fork files + inventory: `~/workspace/tmp/frontline-ai-mod/current-fork/`.

### Applied lessons for Powder (lead synthesis, 2026-12-30 — owner-approved to keep; Opus 5.6 medium consult commissioned the same night to stress-test them and translate the numbers before the command pass)

1. **Per-sector judgment beats army-wide posture** (their v12 reversal) — no global aggression dial; layers judge their own sector on their own clocks.
2. **The abort number is the most valuable number.** Every play/layer gets a quit condition as a tuned ratio + time. Existential for us: the horde is endless, our men are a flow — feeding a lost bay loses the war of rates.
3. **Assignment fit outweighs headcount** — man-to-position scoring (firing step, nests, runner jobs) weighted hard; a smaller company in the right bays beats a bigger one smeared.
4. **Entrenchment = time converted to strength** — dig depth and time-in-position as a real multiplier; makes the setup phase, dig crews, and early-wave pressure matter.
5. **Don't over-pin** (hold fraction fell 0.2 → 0.1) — most of the line must be able to shift; the Corps reserve stays genuinely uncommitted.
6. **A thin brain of named sector states** (stable / bending / cracking / breaking) computed from reports the sim already produces; plays key off states.
7. **Doomed plays die on the drawing board** — launch thresholds, so the AI never spends the player's army on a counterattack that scores badly in a sector he isn't watching.
8. **Green troops get a work-up** — fresh levy companies stage behind the reserve line before first commitment (they arrive as a flow; it costs one rule). The horde doesn't bother — the asymmetry is the point.
9. **Tables stay per-layer; tune one at a time** — the fork's scope crept to 434 defines game-wide, where nothing can be attributed. Ours stay owned by layer.

Lead's build-first three, if the command pass were briefed tomorrow: **abort numbers, sector states, assignment-fit weights.** Honest limit: the fork's *values* don't transfer (HOI4 combat is abstract; ours is per-man physical, real-time, flow-fed) — the *architecture* transfers: weights + thresholds + named states + plays with aborts.

---

## Addendum 2026-12-30 (late) — Group first: skeletons (OWNER RULING)

John's egg-or-chicken question — do you get the units first, or make the group first and produce into it? — is ruled: **group first.**

- A formation is created as a **skeleton**: name, place in the ladder, desired composition, sector. It exists on the org view from creation, at whatever strength it currently has — including zero. A paper formation can hold a plan; a 30% formation holds its sector at 30%.
- **Production fills skeletons.** Companies are built to their recipes and allocated into open slots — this is the mechanism underneath "production output lands at Corps and is allocated down" (Dec 28 addendum). Fresh companies march from the gate straight to their parent formation; reinforcement is automatic, and the player's real decision is *which skeleton eats first*.
- **Orders precede men.** HQ/division orders (sector, stance, plays when they land) are given to the skeleton and execute at current strength. The setup phase is therefore drawing the army you intend to have; the battle is watching the skeletons fill while they fight short — the quartermaster-under-fire loop, made structural.
- **Exception path:** survivors of a shattered formation, and companies built unattached, collect in a **Corps pool** and are attached into skeletons by the player or the Corps AI — with reattachment friction (the HOI3 reorganization cost from the Dec 30 addendum), so attaching is a decision, not a reflex.
- Consistency note: the company recipe was already group-first (a template production builds into, fighting understrength while filling). This ruling extends that one pattern up the whole ladder — every level is a promise the city keeps at a rate.

---

## Addendum 2026-12-31 — Frontline-numbers consult: verdicts on the nine lessons

Opus 5.6 medium consult (owner-ordered 2026-12-30; report `~/workspace/research_notes/frontline-numbers-consult-20261231/report.md`). It worked from the brief alone — every number below is a playtest starting point, none sim-tested. The nine lessons after stress-testing:

- **Killed/changed:** (2) The abort number alone is wrong here — a strength-ratio abort is unusable when our own reference battle starts at 2:1 against (a 1.4 rule retreats at second one). Replaced by **exit margin** = time-to-break ÷ time-to-leave, trigger at <2, measured on *staying power* (fit men × cohesion × ammo; break point 0.35). Leaving takes ~2–4.4 min at our scale (assumed 100 m lines, 1 m/s, 1 man/s per connector — to be replaced by the walking test), so the communication trenches literally set how long a sector may hold. (5) The pinned fraction is dropped; replaced by **uncommitted-reserve floors** (Division 45/30/25 front/support/reserve, floor 10%; Corps reserve 15%, floor 5%) — HOI4's 0.1 survives as the last-men floor, not as men nailed down.
- **Split:** (4) Entrenchment = *digging* (stays with the trench) vs *settling* (belongs to the men, curve 1−e^(−t/3), lost on a line change, half kept to the next bay; benefit to aim/readiness, never protection — the trench already stops bullets). (3) Assignment fit's real engine is **crowding** (beyond a position's places, a man is worth 0.3) — worked example: 14 men in the right jobs beat 20 smeared by 27%; anti-churn rules: move only for +25%, 90 s dwell, ≤2 of 20 at once, empty MG nest excepted.
- **Survives:** (1) per-sector judgment, with the exception that losses-vs-recruits is judged at Corps/HQ; (6) sector states — strongest lesson — as Stable/Bending/Cracking/Breaking keyed to staying power + exit margin, with anti-flicker hysteresis (15 s worsening, 60 s + 0.05 improving); (7) doomed-play veto survives for attacks only — Give Ground must never be vetoable; (8) training floor 80% / crisis 70% (the arithmetic: cutting training releases a one-time burst, not a bigger flow, while the camp has room).
- **Half-breaks:** (9) tables stay separate, but the TIME settings are coupled — connector speed moves every layer's abort timing; tune those as one group.
- **New from the consult (not in the nine):** the neighbour rule — a withdrawing unit's neighbours must match, block or cover within 20 s (flagged as the biggest gap in our design); the recruit-minutes ledger ("this battle has cost 19 minutes of recruits" — the reference battle's 188 losses ≈ 19 min at 10/min); plays verdict: test **Give Ground and Plug first**, Counterpunch next, Creep/Lunge held until the defence works (Plug belongs in Bending: a regiment from the reserve line needs ~4.7 min to arrive).
- **Corrections to the consult, from the record:** its grade table assumed ash-grave C is the TOP grade — ours is the opposite (A standard, B foundry steel, C cheapest, a different kind with a cost); the settling values need re-mapping onto that order. Its "188 losses" question is answered: ours. Its 20-minute battle frame is longer than our ~5-minute reference battle, which makes the exit-margin argument stronger, not weaker.
- **Cheapest test sequence (consult's):** (1) log-only on the reference battle — record staying power/exit margin/state every 10 s, check Cracking precedes collapse by ≥1 leaving-time; (2) walking test, no enemy (20/80/320 men, 1/2/4 connectors); (3) abort test at margins 1.5/2.0/2.5; (4) 14-v-20 crowding test; (5) fallback test, empty vs 10%-party support line.
