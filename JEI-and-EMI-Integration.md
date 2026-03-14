# JEI & EMI Integration

Research Cube integrates with both **JEI** (Just Enough Items) and **EMI** (Easy Mod Inventory) to expose Drive Crafting recipes in the in-game recipe viewer. Both integrations are optional the mod works fully without either installed.

---

## Drive Crafting Category

When JEI or EMI is installed, a **ResearchCube Drive Crafting** category appears in the recipe viewer. It lists all registered `researchcube:drive_crafting` recipes.

Each entry in the category shows:

- The required **Drive tier** and Drive item
- The required **ingredients**
- The **resolved output item** the actual item that will be crafted, not just the recipe ID string

---

## Recipe Output Resolution

Drive Crafting recipes are defined by a `recipe_id` string. At display time, Research Cube's `RecipeOutputResolver` looks up that recipe ID and resolves it to a concrete `ItemStack` so the recipe viewer can show the output icon and name correctly.

---

## JEI Details

- Plugin class: `ResearchCubeJEIPlugin` annotated with `@JeiPlugin`
- Category: `DriveCraftingCategory`
- JEI is declared `compileOnly` the mod loads and runs correctly without JEI on the classpath at runtime
- JEI version required: 19.21.x

---

## EMI Details

- EMI recipe category registered separately from JEI
- Full feature parity with the JEI integration (same Drive tier display, ingredient list, output resolution)
- EMI is declared `compileOnly`
- EMI version required: 1.1.x

---

## Using Recipe Lookup

With JEI or EMI installed:

1. Open JEI/EMI (typically `R` to show recipes for an item, `U` to show uses).
2. Search for a Drive item or an output item to find its Drive Crafting recipe.
3. The recipe entry shows the Drive, all ingredients, and the output.

The **Drive Inspector** (Research Chip item) also uses JEI/EMI output resolution to show human-readable output names when inspecting a Drive's stored recipe IDs.

---

## Without JEI or EMI

The mod functions normally. Drive item tooltips show stored recipe IDs as plain strings. The Research Book screen shows recipe pool IDs but cannot resolve them to item names. The Drive Inspector shows IDs only.

---

## Related Pages

- [[Drive Crafting Table\|Drive-Crafting-Table]] how Drive Crafting works in-game
- [[Research Book & HUD\|Research-Book-and-HUD]] Research Chip and Drive Inspector
- [[Datapack Drive Crafting Recipe Schema\|Datapack-Drive-Crafting-Recipe-Schema]] add recipes visible in JEI/EMI
