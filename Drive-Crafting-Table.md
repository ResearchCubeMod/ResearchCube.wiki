# Drive Crafting Table

The Drive Crafting Table converts an **imprinted Metadata Drive** into an item by combining it with the required ingredients in a 3×3 crafting grid.

---

## What Is an Imprinted Drive?

When research completes in the Research Station, a recipe ID is written into the Drive's NBT data. This is called "imprinting". A single Drive can hold multiple recipe IDs up to its tier's `maxRecipes` capacity (e.g., 4 for BASIC tier, 8 for ADVANCED tier).

You can inspect a Drive's stored recipes using a **Research Chip** (`researchcube:research_chip`) right-click the Chip on the Drive to open the Drive Inspector screen, which lists every imprinted recipe ID and its resolved output item name.

---

## How to Craft

1. **Right-click** the Drive Crafting Table (`researchcube:drive_crafting_table`) to open the crafting grid.
2. Place the **imprinted Drive** anywhere in the 3×3 grid.
3. Place the required **ingredients** in any remaining slots (shapeless by default).
4. The output item appears in the result slot.
5. Take the output. The Drive **remains in the grid** and can be reused for additional crafts.

> The Drive must contain the exact `recipe_id` that the Drive Crafting recipe JSON specifies. A Drive from a different research (or with no matching ID) will produce no output.

---

## Shapeless vs. Shaped Recipes

Most Drive Crafting recipes are **shapeless** ingredients may go in any order around the Drive.

Some recipes are **shaped** they use a `"pattern"` and `"key"` in the recipe JSON, and ingredients must be placed in specific positions. The Drive occupies the grid position corresponding to its key character in the pattern.

---

## Relevant Recipe Fields

| Field | Description |
|---|---|
| `type` | `"researchcube:drive_crafting"` |
| `recipe_id` | The ResourceLocation string that must match an ID imprinted on the Drive |
| `ingredients` | Array of ingredient objects (shapeless) or omitted for shaped |
| `pattern` / `key` | Shaped recipe layout (follows standard NeoForge shaped format) |
| `result` | Output item: `{"id": "<item_id>", "count": N}` |

Up to 8 ingredient slots are available in addition to the Drive slot.

For the full recipe JSON schema and examples, see [[Drive Crafting Recipe Schema\|Datapack-Drive-Crafting-Recipe-Schema]].

---

## Capacity and Full Drives

A Drive is "full" when it has reached the `maxRecipes` limit for its tier. A full Drive can still be used in the Drive Crafting Table; any imprinted recipe on it can be crafted. It simply cannot receive any further imprints from the Research Station.

---

## Example Flow

```
Research Station completes "Basic Circuit" research
  → Drive (metadata_reclaimed) receives recipe_id "researchcube:basic_circuit_recipe_1"

Drive Crafting Table
  → Place metadata_reclaimed in grid
  → Place 4× iron_ingot + 2× redstone (ingredients per JSON)
  → Output: minecraft:comparator ×1
  → Drive remains in the grid (reusable)
```

---

## Related Pages

- [[Research Station\|Research-Station]] how research imprints the Drive
- [[Research Tiers\|Research-Tiers]] Drive capacity per tier
- [[Datapack Drive Crafting Recipe Schema\|Datapack-Drive-Crafting-Recipe-Schema]] write your own recipes
- [[JEI & EMI Integration\|JEI-and-EMI-Integration]] browse Drive Crafting recipes in-game
