# Roadmap — how Powder and Hunger gets built (drafted 2026-12-24)

**Where we are:** the world is designed and its pieces exist as art — swarm (Voice/Hand/Drone, animated), regulars + variant + levies (animated), the city, the front terrain. Nothing is a game yet: no engine, no code. The plan below goes from art pile to a battle you can play, smallest proof first.

## Stage 1 — Finish the design lock (days, mostly done)
- Rule the open questions: Win or Hold; the Chapel's arch mark (sketch delivered).
- Remaining art already in flight: levy 2, guardsman variant 2, shoot re-time, gameplay sketches.

## Stage 2 — The one giant map (art pass)
- Join the front map and the city into ONE continuous map: swarm plain → defence ground → road → gate, city standing on it at 3 km. Terrain only — trenches are the player's to dig, so the map ships with NO fixed defences.
- Deliverable: one heightmap + ground the engine can load.

## Stage 3 — Engine + greybox battle (the first code)
- Pick the engine (open decision — the bake-and-rotate sprite ruling and 5–10k unit counts drive it).
- Greybox: one company of regulars on the real ground vs a drone carpet. Free movement, the flare order working, men taking cover. Ugly, no UI. **This proves the core fight.**

## Stage 4 — The zoom ladder (the signature, prototype early because it's the risk)
- NATO symbol → brigades → battalions → companies → individual men, one continuous zoom, same units all the way down.

## Stage 5 — Command and supply skeleton
- HQ groups the player builds in the setup phase; companies/battalions/brigades/divisions; trucks assigned inside the HQ, driving the road; the three clocks (powder / food / relic charge) draining and biting.

## Stage 6 — The swarm's mind
- Hierarchy behaviour: Hands run patches, the Voice directs, flare = orders; kill a Hand and its patch loses alignment; kill the Voice's local presence and drones go stubborn. Swarm eats the dead (bodies are a resource to deny).

## Stage 7 — First playable battle
- Setup phase → waves → line holds or breaks → fallback up the road → last stand at the gate → score (per Win or Hold). One battle, end to end, fun or we fix the loop here before any more content.

## Stage 8 — Vertical slice and content
- The battle polished once: sound, UI, the look-back view, the grave field filling. Then more content (units, a second city district fight, campaign shape) only after the loop is proven fun.

**Rule of the road:** no stage starts until the stage before it is proven in the hand, not on paper. Art passes keep feeding stages 3–7 as needed, never ahead of them.
