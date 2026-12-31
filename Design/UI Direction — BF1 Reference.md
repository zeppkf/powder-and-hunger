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

## The zoomed-out org layer (owner, 2026-12-30 — HOI3 OOB map)

Owner-supplied screenshot filed in References: [[HOI3 OOB — Zoomed-Out Org View.png]]. John's direction: at full zoom-out the command view should look like this — **"not exactly the same, but the organization levels."** What transfers is the org chart drawn ON the map: the theatre/army HQ sits deep in the rear, each level below it steps toward the front (army group → army → corps → division), every HQ a node, and **link lines draw the reporting chain** — solid blue for the selected HQ's links, dashed for subordinate links — with the fighting units clustered as small counters along the front itself. You read the whole army's skeleton at a glance: who reports to whom, where the chain is long, where it's thin.

Translated to Powder, inside the BF1 language above (thin lines, quiet chrome — not HOI3's chunky counters):
- Our ladder is HQ → Corps → Division → Regiment → Battalion, with companies as the front-line counters. One valley, one army: far fewer nodes than the screenshot's continent — the readability transfers, the density doesn't, and shouldn't.
- The chain has real geography here: the city and HQ at the rear, 3 km of road, the trench system at the front. The org layer IS the supply/responsibility map.
- **Link lines can carry state:** a fresh link (recent reports) drawn solid, a stale one fading or dashed — the responsiveness rule (distance and size tax report freshness) becomes something the player *sees*, not a hidden number.
- The enemy's org layer shows only what has been scouted — observation posts and contact reveal their chain the way ours is simply known.
- **The HQs are local (owner, 2026-12-30).** Every node is a physical place on our one map, not an abstract marker: a battalion's HQ is its command group behind its own sector, the trench post is the physical supply node (already ruled), Corps HQ sits further back, HQ at the city. The zoomed-out nodes stand where those HQs actually are, and the link lines run over the real routes reports travel — the road and the communication trenches. An HQ can therefore be *found, shelled, and overrun* where it sits; the org view is terrain, not overlay.

## The command tree panel (owner, 2026-12-30)

Owner direction: **a side menu, Paradox-style in structure, BF1 in aesthetic — a command-structure tree where you produce the skeleton**: Company > Battalion > Regiment > Division > Corps, built and edited as a tree. This is the group-first ruling's interface ([[HOI4 Layer — Brainstorm 2026-12-26]], Dec 30 addendum): the tree panel is where skeletons are born.

- **One chart, two projections.** The tree and the zoomed-out org layer on the map are the same object. Build or edit in the tree and the map's nodes and link lines update; select a node on the map and the tree expands to it; select in the tree and the camera can jump to that HQ's physical location (HQs are local — above).
- **A node row carries:** the formation's name and level mark, its sector, its state (from the sector-state flags), and above all its **fill bar — current strength against desired composition**. A skeleton is a promise; the bar is the promise being kept. A hollowed-out formation reads hollow in the tree exactly as on the map.
- **Producing the skeleton:** add a child slot under any node (a new company under a battalion, a new battalion under a regiment), set its desired composition (company recipes at the bottom level), and it exists immediately at 0% — on the tree, on the map, under orders.
- **Who eats first is tree order.** Within a parent, the order of children is the production-allocation priority — no separate priority screen. Drag to reorder.
- **The Corps pool lives here too:** unattached companies and survivors collect under Corps; dragging one into a skeleton slot attaches it (the reattachment friction cost shows before you confirm).
- BF1 discipline applies: the panel is edge-anchored, slides over the deploy map rather than replacing it, thin uppercase type, quiet chrome — a Paradox tree wearing BF1's clothes, not Paradox's.
- **Drag is the verb, on both surfaces, seamlessly (owner, 2026-12-30).** Formations are NATO symbols you pick up and move: drag a symbol on the MAP to move the formation; drag a node in the TREE to re-parent it; drag across the seam — a map symbol dropped on a tree node attaches to it, a tree node dragged out onto the map places it. No modes, no attach dialogs. Two different operations wear the one gesture, and the design keeps them distinct underneath: **map drags are movement** (an order — in the setup phase it's free placement; mid-battle the formation physically marches, exposed, and dig crews work any new ground), while **tree drags are parentage** (reorganization — the friction cost applies when the parent actually changes mid-battle; free in setup). A formation dragged to a sector with no trenches inherits that sector's trench graph as-is — or the absence of one.

## What we do not take
FPS furniture with no strategy meaning: weapon slots, revive prompts, ticket counters as such. If an element exists in BF1 because a man is holding a gun, it does not come across; if it exists because a commander needs to read a battle at a glance, it does.

## Where it lands
UI work belongs with the command pass and the first-playable stage; this reference is filed now so the drawing stage (S5) and everything after inherits it. It changes no running sim work.

Related: [[Art Direction]] · [[HOI4 Layer — Brainstorm 2026-12-26]] · [[Animation and Effects Standards]]
