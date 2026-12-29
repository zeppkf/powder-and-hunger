# Animation and Effects Standards

Adopted by John 2026-12-29, from two r/aigamedev posts he sent the same night:
- "One rule that made the effects in my AI-made game look better" — https://www.reddit.com/r/aigamedev/comments/1yu1h6e/one_rule_that_made_the_effects_in_my_aimade_game/
- "Game dev techniques that will (probably) make your game better" — https://www.reddit.com/r/aigamedev/comments/1yu82op/game_dev_techniques_that_will_probably_make_your/

These are standing standards for briefs and grading, not inspiration. A clip or effect that does not meet them does not pass.

## Standard 1 — Every animation has three moments
**Anticipation, execution, recovery — each with a recognizable key pose.** AI builders skip straight to execution, which is why AI animation reads weightless and robotic (the failure John's eye caught in December). Therefore:
- Every clip brief names its three key poses and rough timings before work starts. (Levy firing: brace/shoulder → shot and recoil → work the reload. Trench climb, muzzle-jab, drag, tend — all decompose the same way.)
- Grading checks stills of the three poses at game size (100 px); a pose that does not read at game size is not a key pose.
- Source motion from reference video where possible: watch the clip, measure each movement's duration, map the most expressive pose per moment, build to that. References go to the builder direct, as always.

## Standard 2 — Big moments mark subject, light, and ground
When something big happens and the world does not react, effects look flat. Every major event must leave a mark in **three places**:
- **Subject** — the thing itself changes and stays changed: a wreck remains, armour is holed, a man is down and stays down.
- **Light** — the event lights its surroundings: muzzle flash, blast glow, tracer light on the trench wall.
- **Ground** — the earth keeps the receipt: crater, scorch, dirt thrown and settled, grass flattened.
This is the design law over the AI-5 effects shelf (dirt geysers, staying blood, powder haze, ricochets): an effect is not done until all three channels are answered. **Budget caveat (open, decide at AI-5 briefing):** persistent ground marks at our scale — thousands of events on a 4.5 × 8.25 km map — need a marks layer in the tile system with fade/persistence budgets; persistence is a cost decision, not a default.

## From the techniques list — what transfers to Powder
- **Telegraphing (a requirement, not a nicety).** Heavy enemy actions — a Half-Changed charge, a Voice attack, incoming mortar fire — get a readable wind-up (the post's class of timing: ~0.4–0.6 s, scaled to our ranges) with a visual and audio cue. Our player cannot dodge; he *decides*. Telegraphing is what gives him time to commit the reserve or order the fallback — it is what makes the Corps decisions playable. Telegraphs must read at NATO zoom, not only close up.
- **Audio variation (for the sound pass).** Randomize pitch and volume ±5–10% on repeated sounds (shots, hits, footsteps) and use material-specific impact sounds (wood / metal / flesh / earth). Thousands of rifles must not sound like one robot. Cheap, high value.
- **Pseudo-random distribution / pity timers — a deliberate lever only.** Shaping odds (morale breaks, weapon jams, crit-style events) so dry streaks feel fair is a legitimate tuning tool, but it changes battle feel and hashes. It is adopted per-system by an explicit call, never as a silent default; seeded determinism stands.
- **Hitstop — NOT adopted.** Freezing the world on impact is impossible in a multi-thousand-man continuous sim and would break its flow; our impact feedback comes from Standard 2 plus sound. (Cosmetic view-layer slow-down on the very largest events — a Voice dying — may be considered at AI-5; the sim never stops.)

Related: [[Art Direction]] · [[HOI4 Layer — Brainstorm 2026-12-26]] · [[Scale]]
