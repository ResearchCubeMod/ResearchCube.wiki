# Fluid System

Research Cube adds four custom research fluids. Each fluid is tied to one or more research tiers and must be loaded into the Research Station's fluid tank before research can begin.

---

## The Four Research Fluids

| Fluid | Registry ID | Typical Tier(s) | Bucket Registry ID |
|---|---|---|---|
| Thinking Fluid | `researchcube:thinking_fluid` | BASIC | `researchcube:thinking_fluid_bucket` |
| Pondering Fluid | `researchcube:pondering_fluid` | ADVANCED | `researchcube:pondering_fluid_bucket` |
| Reasoning Fluid | `researchcube:reasoning_fluid` | PRECISE | `researchcube:reasoning_fluid_bucket` |
| Imagination Fluid | `researchcube:imagination_fluid` | FLAWLESS, SELF_AWARE | `researchcube:imagination_fluid_bucket` |

Each fluid has a source block, a flowing variant, a custom color and texture, and a bucket item. Fluid buckets have a stack size of 1 and a craft remainder of the vanilla empty bucket.

---

## Obtaining Fluid Buckets

Fluid buckets are crafted in a standard crafting table using `minecraft:crafting_shaped` recipes included with the mod. The exact ingredient patterns are defined in the recipe JSONs at `data/researchcube/recipe/`. Browse them in JEI or EMI if those mods are installed.

---

## Filling the Research Station Tank

1. Craft the appropriate fluid bucket for the tier of research you want to run (see table above).
2. Open the Research Station GUI (right-click the block).
3. Place the filled bucket into the **Bucket In** slot (slot 8).
4. The fluid drains from the bucket into the tank automatically.
5. The empty bucket moves to the **Bucket Out** slot (slot 9) take it back.

The tank holds up to **8,000 mB** (8 buckets of the same fluid). Only one fluid type can be in the tank at a time.

The **fluid gauge** in the UI shows the current fluid type and the amount in mB.

---

## Using Fluid in Research

When you click **Start** on the Research Station, both the item costs and the required fluid amount are consumed from the tank. If you click **Stop/Cancel**, the consumed fluid is refunded back to the tank.

The fluid requirement for each research is defined in its JSON `fluid_cost` field:

```json
"fluid_cost": { "fluid": "researchcube:thinking_fluid", "amount": 1000 }
```

---

## Draining the Tank

Click the **Wipe Tank** button in the Research Station UI to drain the tank completely. This sends a packet to the server and removes all fluid. The fluid is lost it is not returned to a bucket.

---

## Related Pages

- [[Research Station\|Research-Station]] tank slot layout and UI elements
- [[Items & Blocks\|Items-and-Blocks]] bucket registry IDs and stack behavior
- [[Research Tiers\|Research-Tiers]] which tier uses which fluid
- [[Datapack Research Definition Schema\|Datapack-Research-Definition-Schema]] `fluid_cost` field reference
