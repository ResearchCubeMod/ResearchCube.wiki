# Research Station

The Research Station is the heart of Research Cube. It is a GeckoLib-animated block where you load a Drive and Cube, supply items and fluid, and run research jobs that imprint recipe IDs onto the Drive.

---

## Placing and Opening

Place `researchcube:research_station` in the world and **right-click** it to open the GUI. The block plays its idle animation continuously once placed.

---

## Slot Layout

The Research Station has **10 slots**:

```
┌─────────────────────────────────────┐
│ [0: Drive]  [1: Cube]               │
│                                     │
│ [2] [3] [4] [5] [6] [7]  Cost Slots │
│                                     │
│ [8: Bucket In]  [9: Bucket Out]     │
└─────────────────────────────────────┘
```

| Slot | Index | Accepts | Notes |
|---|---|---|---|
| **Drive** | 0 | Metadata Drive | Must match the research tier exactly |
| **Cube** | 1 | Cube | Must be ≥ research tier |
| **Cost 1** | 2 | Any item | Consumed on Start, refunded on Cancel |
| **Cost 2** | 3 | Any item | Consumed on Start, refunded on Cancel |
| **Cost 3** | 4 | Any item | Consumed on Start, refunded on Cancel |
| **Cost 4** | 5 | Any item | Consumed on Start, refunded on Cancel |
| **Cost 5** | 6 | Any item | Consumed on Start, refunded on Cancel |
| **Cost 6** | 7 | Any item | Consumed on Start, refunded on Cancel |
| **Bucket In** | 8 | Filled fluid bucket | Drains into the tank; empty bucket goes to slot 9 |
| **Bucket Out** | 9 | (output only) | Empty bucket appears here after tank filling |

---

## Fluid Tank

- **Capacity:** 8,000 mB (8 buckets)
- Holds one fluid type at a time
- Displayed as a gauge in the UI showing fluid type and current amount
- **Filling:** place a filled Research Fluid bucket in slot 8
- **Draining:** click the **Wipe Tank** button in the UI (sends a server-side packet to drain the tank)

The fluid required by a research entry is consumed when you click **Start**. If you cancel, the fluid is refunded to the tank.

---

## UI Elements

| Element | Description |
|---|---|
| Research list | Scrollable list of all available research; tier-colored text; lock icon for locked entries |
| Prerequisite tooltip | Hovering a locked entry shows the full prerequisite tree |
| Active research name | Shown in tier color above the progress bar while researching |
| Progress bar | Gradient bar filling 0–100% as research advances |
| Fluid gauge | Shows current fluid type and amount (mB) |
| **Start** button | Enabled when all requirements are met and no research is active |
| **Stop/Cancel** button | Enabled while research is active; refunds items and fluid |
| **Wipe Tank** button | Drains the fluid tank at any time |

---

## Research Requirements Checklist

Before clicking **Start**, verify:

1. **Drive** (slot 0) tier must **equal** the research tier
2. **Cube** (slot 1) tier must be **≥** the research tier
3. **Cost slots** (slots 2–7) all required items present in correct counts
4. **Fluid tank** correct fluid type and sufficient amount (listed per-research in its JSON)
5. **Prerequisites** all required prior research completed (shown by lock icon)

---

## Research Progress

- Duration is defined in the research JSON as `duration` (in ticks; 20 ticks = 1 second)
- Actual duration = `duration × researchDurationMultiplier` (config, default 1.0)
- A looping ambient sound plays during research and stops on completion or cancel
- On completion, one recipe ID is chosen from the research's `recipe_pool` by weighted random and imprinted onto the Drive
- If the Drive is full (`maxRecipes` reached), research completes but no recipe is imprinted (a warning is logged to the server console)

---

## GeckoLib Animation

The Research Station uses a GeckoLib model:

- **Model:** `geometry.unknown`
- **Texture:** `research_station.png` (128×128)
- **Animation:** `animation.researchstation.idle` 24-second loop
- **Bone hierarchy:** `ResearchStation → base, top, screen, Brain (→ center, b1–b8)`
- The **Brain** bone rotates 360° on all axes and bobs vertically for the full loop duration

---

## Related Pages

- [[Getting Started\|Getting-Started]] step-by-step first research walkthrough
- [[Research Tiers\|Research-Tiers]] tier rules and Cube/Drive pairing
- [[Fluid System\|Fluid-System]] how to obtain and fill research fluids
- [[Drive Crafting Table\|Drive-Crafting-Table]] what to do with the imprinted Drive
- [[Configuration]] adjust research duration and cost multipliers
