# Sort It!

**Can you sort waste right — before it hits the floor?**

A fast, playable arcade game about sorting waste correctly. Items drop down the chute and you tap the right bin — **Recycle, Compost, Landfill or E-waste** — before the item hits the floor. Sort fast, keep your streak alive, and learn the rules that keep good recycling out of the trash — and trash out of the recycling.

Built for **Arbiter Hacks V1** — **Theme Track: Rethinking Waste**, December 2026.

![Menu](screenshots/1-menu.png)
![A round](screenshots/2-round.png)
![Level complete](screenshots/3-level-complete.png)

## How to play

1. **Watch the chute.** An item drops from the top — you have a few seconds before it hits the floor.
2. **Tap the right bin** (or press 1–4 on a keyboard): ♻️ Recycle, 🌱 Compost, 🗑️ Landfill, 🔌 E-waste.
3. **Score.** A correct sort earns 100 points, plus a speed bonus and a streak bonus. A wrong sort — or letting the item hit the floor — costs one of your 3 hearts and breaks your streak.
4. **Learn.** Every sort shows a one-line reason: why that item goes in that bin.
5. **Climb.** 10 items per level, 3 stars per level. Get 6+ right to unlock the next level; 8+ for 2 stars, all 10 for 3 stars. Higher levels drop faster and throw trickier items at you — greasy pizza boxes, plastic bags, coffee cups.
6. **Daily Challenge.** A new seeded 10-item challenge every day, with its own leaderboard.

Also included: 9 achievements, streaks, a local all-time leaderboard, a daily leaderboard, and a **Why It Matters** screen with one verified waste fact per level.

## Run it

No build step, no install, no network needed. Just open the file:

```bash
# Option 1 — open directly
open index.html

# Option 2 — serve it
python3 -m http.server 8000
# then visit http://localhost:8000
```

That's it. The whole game is one self-contained `index.html` — vanilla JS, no framework, no external assets.

## The waste problem this tackles

Most household waste is sorted wrong. When recyclables land in the trash, valuable material is buried. When trash lands in the recycling, whole truckloads get rejected and landfilled anyway. Only about 9% of all plastic ever made has been recycled. Food rotting in landfills makes methane, a greenhouse gas far stronger than CO₂. And e-waste — the fastest-growing waste stream on Earth — leaks toxins when it is dumped.

People usually want to sort correctly — they just don't know which bin takes a greasy pizza box, a dead battery, or a coffee cup. Sort It! teaches the rules by doing: fast, memorable sorting with instant feedback and a one-line reason for every item, so the rule sticks.

**How success is measured:** the game's headline metric is the **correct-sort rate** — the share of items a player puts in the right bin. It is shown on the menu and after every level. The goal is a correct-sort rate above 90%: at that level, sorting habits actually keep material out of landfill instead of contaminating the recycling stream. A second measure is retention: players who return for the daily challenge keep practising, and practice is what turns a game's lesson into a household habit.

## Facts used in the game

Every figure in the game was verified against a published source (Dec 8, 2026). One fact appears per level:

| Level | Fact | Source |
|---|---|---|
| 1 | Recycling one aluminium can saves enough energy to run a TV for 3 hours. | US EPA / Reynolds Metal Co. |
| 2 | Only about 9% of all plastic ever made has been recycled. | Geyer et al., Science Advances (2017) |
| 3 | Recycling one ton of paper saves about 17 trees. | US EPA |
| 4 | Food rotting in a landfill makes methane, a greenhouse gas far stronger than CO₂. Composting stops it. | US EPA / IPCC |
| 5 | E-waste is the fastest-growing waste stream in the world. | UN Global E-waste Monitor |
| 6 | Recycling aluminium uses 95% less energy than making it from scratch. | Aluminum Association |
| 7 | A single lithium battery tossed in the trash can spark a fire in a truck or landfill. | US EPA |
| 8 | Glass is 100% recyclable and can be recycled endlessly without losing quality. | Glass Packaging Institute |
| 9 | The average person in the US throws away about 5 pounds of trash a day. | US EPA |
| 10 | A plastic bag can take hundreds of years to break down in the environment. | UNEP |

Bin calls follow standard curbside guidance; local rules vary, and the game says so on screen.

## The items

40 waste items across the four bins, in three difficulty tiers:

- **Tier 1 — obvious:** aluminium can, glass bottle, banana peel, chip bag, old phone.
- **Tier 2 — needs thought:** eggshells, coffee grounds, tin can, printer cartridge, disposable coffee cup.
- **Tier 3 — tricky (the ones people get wrong):** greasy pizza box (landfill — grease ruins recycling), plastic shopping bag (landfill — bags jam sorting machines), clean pizza box (recycle — only clean cardboard recycles), CFL bulb (e-waste — mercury), juice pouch (landfill — foil-plastic can't be separated).

## Tech

- One self-contained `index.html` — vanilla JS, no framework, no build step, no external assets, no network calls.
- Progress (score, stars, achievements, leaderboards) in `localStorage`.
- Deterministic seeded item picks per level (replays vary); `?demo=1` shortens the fall for testing.
- Verified headlessly with Playwright: 21/21 checks passed (full level playthrough, wrong-sort and timeout handling, keyboard play, stars, achievements, leaderboard, daily challenge, phone + desktop layouts, zero console errors).

## License

MIT. See [LICENSE](LICENSE).
