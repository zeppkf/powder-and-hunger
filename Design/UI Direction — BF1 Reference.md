# UI Direction — Battlefield 1 Reference

Ruled by John 2026-12-29 ("i want the ui to be referenced to bf1 ui"), with three screenshots he supplied, filed in References:
- [[BF1 UI — In-Game HUD.jpg]] — the in-battle HUD
- [[BF1 UI — Main Menu.jpg]] — the front-end menus
- [[BF1 UI — Deploy Map.jpg]] — the deploy / strategy map

Reference means **language and layout**, per the standing legal line: no BF1 assets, icons, or fonts are lifted. What we take is how it behaves.

## The language
Thin geometric sans-serif, uppercase, wide letter-spacing. White text on almost nothing — a whisper of translucent dark only where legibility needs it. Information lives at the **edges**; the centre of the screen belongs to the world. Objective state sits in a **strip at top-centre**. Points of interest are **letters in circles**. The world behind it is mud, smoke and desaturation — the UI stays quiet so the battlefield can be loud. That restraint is the whole trick, and it fits Powder's browns/grays/haze palette directly.

## Screen by screen, translated to Powder
- **The deploy map is our core screen.** Their version: top-down map, sector letters in circles (blue friendly / red enemy diamond), thin white boundary lines, score-and-timer strip top-centre, faction tag top-left, command bar along the bottom. Ours: the full-map command view — objective/sector letters in circles, **frontlines drawn as those thin white boundaries**, the top-centre strip carrying wave and hold status, our faction tag top-left, and the bottom bar holding **production income and the selected formation's commands** (their class/loadout bar becomes our command bar). Our NATO symbols live inside this language as you zoom, they do not fight it.
- **The in-battle HUD is discipline, not furniture.** Objective banner top-centre ("DEFEND THE SECTOR" → ours: the current order — HOLD THE LINE, WAVE 7 INCOMING), circular minimap bottom-left, everything else small and edge-anchored. Our analogs: selected formation's companies and job-table state bottom-left (their squad list), production stock and income bottom-right (their ammo counter). Nothing floats over the fighting.
- **The menus are the front-end standard.** Thin top nav, big quiet type, image cards over a blurred battlefield. Our setup and company-designer screens follow this: the company recipe presented as clean cards, never spreadsheet chrome.

## What we do not take
FPS furniture with no strategy meaning: weapon slots, revive prompts, ticket counters as such. If an element exists in BF1 because a man is holding a gun, it does not come across; if it exists because a commander needs to read a battle at a glance, it does.

## Where it lands
UI work belongs with the command pass and the first-playable stage; this reference is filed now so the drawing stage (S5) and everything after inherits it. It changes no running sim work.

Related: [[Art Direction]] · [[HOI4 Layer — Brainstorm 2026-12-26]] · [[Animation and Effects Standards]]
