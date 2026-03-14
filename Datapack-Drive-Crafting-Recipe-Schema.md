# Drive Crafting Recipe Schema

Drive Crafting recipes are placed in `data/<namespace>/recipe/` with `"type": "researchcube:drive_crafting"`. They define what item is produced when a Drive imprinted with a specific `recipe_id` is used in the Drive Crafting Table alongside the required ingredients.

---

## Shapeless Recipe

The most common form. Ingredients can be placed in any order in the grid alongside the Drive.

```json
{
  "type": "researchcube:drive_crafting",
  "recipe_id": "researchcube:basic_circuit_recipe_1",
  "ingredients": [
    { "item": "minecraft:iron_ingot" },
    { "item": "minecraft:redstone" }
  ],
  "result": {
    "id": "minecraft:comparator",
    "count": 1
  }
}
```

---

## Shaped Recipe

Add `"pattern"` and `"key"` fields following the standard NeoForge shaped recipe format. The Drive occupies the grid position corresponding to its character in the pattern.

```json
{
  "type": "researchcube:drive_crafting",
  "recipe_id": "researchcube:shaped_example",
  "pattern": [
    "RDR",
    " I ",
    "RIR"
  ],
  "key": {
    "R": { "item": "minecraft:redstone" },
    "I": { "item": "minecraft:iron_ingot" },
    "D": { "item": "researchcube:metadata_reclaimed" }
  },
  "result": {
    "id": "minecraft:piston",
    "count": 1
  }
}
```

In the shaped example, `D` (the Drive key character) marks where the Drive must be placed. The other characters must be in their specified grid positions.

---

## Field Reference

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | String | **Yes** | Must be exactly `"researchcube:drive_crafting"` |
| `recipe_id` | String | **Yes** | The ResourceLocation string that must be imprinted on the Drive in the grid. Must match exactly, including namespace. |
| `ingredients` | Array | Shapeless only | Array of NeoForge ingredient objects (`{"item": "..."}` or `{"tag": "..."}`). Up to 8 entries. |
| `pattern` | Array | Shaped only | Array of 1–3 strings, each up to 3 characters, defining the grid layout. |
| `key` | Object | Shaped only | Maps each character in the pattern to an ingredient. |
| `result` | Object | **Yes** | Output item: `{"id": "<item_id>", "count": N}` |

---

## Important Notes

- The `recipe_id` in this file must match **exactly** the string that was imprinted on the Drive during research. This means the `recipe_id` here should match an entry in some research definition's `recipe_pool`.
- The **Drive is not consumed** when the craft completes. It remains in the grid and can be reused for additional crafts.
- Up to 8 ingredient slots are available in addition to the Drive.
- Tag ingredients (`{"tag": "..."}`) follow standard NeoForge ingredient syntax.

---

## Linking to a Research Definition

The `recipe_id` value here must appear in at least one research definition's `recipe_pool`. Without a research definition pointing to this recipe ID, the recipe ID will never be imprinted on a Drive and the recipe will be unreachable in normal gameplay (though it will still appear in JEI/EMI).

Example linkage:

Research definition `data/my_pack/research/copper_circuit.json`:
```json
"recipe_pool": ["my_pack:copper_circuit_recipe"]
```

Recipe file `data/my_pack/recipe/copper_circuit_recipe.json`:
```json
"recipe_id": "my_pack:copper_circuit_recipe"
```

---

## Related Pages

- [[Datapack Guide\|Datapack-Guide]] overview and file locations
- [[Datapack Research Definition Schema\|Datapack-Research-Definition-Schema]] `recipe_pool` field that links to this recipe
- [[Example Datapack\|Datapack-Example-Datapack]] full working example
- [[Drive Crafting Table\|Drive-Crafting-Table]] how Drive crafting works in-game
