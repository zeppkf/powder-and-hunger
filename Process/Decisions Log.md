---
title: Decisions Log
tags:
  - type/process
---

# Decisions Log

Every owner ruling, dated, in one place. First entries: project founded and Skirmlings paused (2026-12-22); name chosen — Powder and Hunger (2026-12-22); win-or-hold left OPEN as design question #1 (2026-12-22).

## Threads
[[Process]] · [[Open Questions]]
- **2026-12-23 — Setting pivot (John):** not pike-and-shot. Age of Strife / M30 mood: tech was there and we lost it; a mismash of feudal, industrial, modern and space-age tech; post-apocalyptic but functional. Pike and Shot → Mass and Relic; the Powder Guild → the Artificers; powder economy gains the second clock, relic charge. Name stands — powder is now the makeable half of a two-clock war.
- **2026-12-23 — Mass and Relic endorsed (John):** the mass/relic pairing is the doctrine, with the Invicta framing — bodies pin and bleed, elites commit as hammer or scalpel. Logged in [[Mass and Relic]].
- **2026-12-23 — Powder Economy owner-locked (John):** "I really like this powder economy" — the two-clock system (powder + relic charge) is a locked design pillar.
- **2026-12-23 — The Artificers endorsed (John):** the relic-repair priesthood faction name and concept stand as written.
- **2026-12-23 — Eras ranked, owner's proportions (John):** descendants of a far more advanced humanity, knowledge lost. Base = feudal + industrial (~85%); modern ~10%; space-age relics ~5%. (Atelier recommended <1% relic; owner set 5%.)
- **2026-12-23 — Vehicles: YES (John).** They run, but the world is stuck at industrial with only a basis of modern/space-age knowledge — vehicles are scarce, cranky, hard to build.
- **2026-12-23 — Swarm origin: OPEN (John).** Brainstorm opened in [[Swarm Origins — Brainstorm]]; ruled before any swarm modelling.
- **2026-12-23 — Craftsmen venerated (John):** makers and inventors are honored as the road back to the old greatness — veneration of achievement, not a machine cult. The Artificers stand with that framing.
- **2026-12-23 — Scale anchor (John):** a man is 100 px tall at full zoom; all other zooms derive from there. Bakes at 200–300 px, mosaic crush per class.
- **2026-12-23 — Swarm structure (John):** Atelier's E-strict origin REJECTED ('nah i dont like this'). Owner spec: the swarm is HIERARCHICAL — thousands of mindless drones; a few hundred semi-conscious controllers directing nearby drones; lieutenant types, more conscious (reference seed: Jerad Marantz gaunt featureless-headed humanoid sketch, IG DSsjy-eEku7); special aliens; and a big swarm mind that is probably never seen.
- **2026-12-23 — Standard soldier (John, overruling Atelier where stated):** model the gunner first. He gets the reference image WITH our changes directed. MASK KEPT — full-face coverage is fine/desired (faces are hard to model; everyone's face can be covered). PAULDRON KEPT (metal, lead shoulder). The gun is a COMBO weapon: cast barrel on one end of the ash pole, PIKE at the other end — melee and ranged in one weapon, like the Guard. Everything else from the lead's translation + Atelier's adjustments stands (kettle helm, gambeson, farm spade, lord's colour, hook under the barrel).
- **2026-12-23 — Terrain style (John):** slice 1's look REJECTED — 'way too realistic and too messy and too much detail.' Terrain = INVICTA-style minimal: smooth broad ground shapes, clean colour zones, no micro-texture noise; detail lives in the built things (trench, stakes, pines), not in the ground. Minimal, but with deliberate detail.
- **2026-12-23 — Swarm tiers (John):** model three — the DRONE, the HAND (controller), the VOICE (lieutenant). Design base = the VOICE (the Marantz-seed figure): the tiers DEVOLVE from it — the Hand is the Voice's body plan folded down, the drone is that plan fully collapsed. One body plan at three stages of collapse, not three inventions.
- **2026-12-23 — One specimen (John):** the swarm is ONE organism, not a species — the lead's 'One Body' frame adopted. Voice, Hand and Drone are organs/forms of a single specimen at three stages of formation; the Mind is its buried inside, never seen. (Atelier's Choir control-wave is the signalling look that rides on it; ancestors stay OUT per his recommendation — the specimen is its own thing.)
- **2026-12-23 — Movement (John):** 8-direction movement REMOVED. Units move and face at ANY angle, free movement like Total War. Sprite pipeline consequence (open, to settle by test): baked sprites must serve arbitrary angles — more bake angles vs smooth in-engine rotation of the 200–300 px bakes.
- **2026-12-23 — Sprite facing method (John):** option (a) — ONE bake per animation, rotated in-engine to the exact facing angle; the mosaic crush cleans up rotation softness. (Pipeline test still owed: one soldier animation rotated through a full circle at delivered 100 px, owner-judged.)
- **2026-12-23 — Terrain style CORRECTED (John, with 10 frames he picked):** slice 2 REJECTED — flat pastel zones read toy-like. Invicta's real ground is TEXTURED BUT DESATURATED: ash-grey cracked earth, mottled tonal patches, rubble/rock scatter, drifting fog, low contrast — the detail is in the SURFACE, the colour stays dead so the armies carry the picture. Frames saved in the slice-3 pass folder (refs/john-frame-*). Supersedes the flat-zone reading of 'Invicta-minimal'.
- **2026-12-23 — Terrain LOCKED (John):** slice 3 accepted AS-IS — 'perfect actually.' No tuning pass: drifts stay gentle, rise stays where it is, palette as rendered. Slice 3's ash ground is now the colour reference for army/swarm value checks.
- **2026-12-23 — Map scale (John):** build the terrain at INVICTA SCALE now — no more 200 m slices. Full battlefield: kilometres of approach plain, the defence line across a valley, horizon mountains. Slice 3's recipe is the ground standard.
- **2026-12-23 — Soldier outfit REDO (John):** v1's weapon (gun-pike 'boomstick') KEPT; the outfit is rebuilt on the feudal-guard homebrew reference he supplied: the STANDARDIZED kit all the reference figures share — dusty-blue long greatcoat, wide steel gorget, rust-brown pauldrons, mail panel at the coat's front, brown belt/pouches — as the helmeted variation WITH backpack, face masked. Reference photos live in the soldier-model-2 pass folder.
