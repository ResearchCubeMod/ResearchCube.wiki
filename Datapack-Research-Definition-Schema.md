# Research Definition Schema

Research definitions are JSON files placed in `data/<namespace>/research/`. The filename (without `.json`) becomes the path component of the research's ResourceLocation: `<namespace>:<filename>`.

---

## All Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | String | No | Display name shown in the Research Station UI and Research Book. Falls back to the ID path if absent. |
| `description` | String | No | Short description shown in tooltips and the Research Book. |
| `category` | String | No | Logical grouping string used for Research Book filtering (e.g., `"circuits"`, `"energy"`). |
| `tier` | String | **Yes** | One of: `IRRECOVERABLE`, `UNSTABLE`, `BASIC`, `ADVANCED`, `PRECISE`, `FLAWLESS`, `SELF_AWARE` (case-sensitive). |
| `duration` | Integer | **Yes** | Research duration in ticks. 20 ticks = 1 second. Scaled by `researchDurationMultiplier` at runtime. |
| `prerequisites` | String or Object | No | Research that must be completed before this one is available. See [Prerequisites](#prerequisites) below. |
| `item_costs` | Array | No | Items consumed when research starts. Refunded on cancel. Counts scaled by `researchCostMultiplier`. |
| `fluid_cost` | Object | No | Fluid consumed from the tank when research starts. Refunded on cancel. |
| `recipe_pool` | Array | No | Recipes that can be imprinted on the Drive when research completes. |

---

## `item_costs`

An array of cost objects. Each object requires:

- `item` item registry ID (e.g., `"minecraft:iron_ingot"`)
- `count` number of items required (integer, default 1)

```json
"item_costs": [
  { "item": "minecraft:iron_ingot", "count": 4 },
  { "item": "minecraft:redstone", "count": 2 }
]
```

You can specify up to 6 item cost entries (slots 2–7 in the Research Station).

---

## `fluid_cost`

A single object with:

- `fluid` fluid registry ID
- `amount` amount in mB (millibuckets)

```json
"fluid_cost": { "fluid": "researchcube:thinking_fluid", "amount": 1000 }
```

Valid fluid IDs:

| Fluid | ID |
|---|---|
| Thinking Fluid | `researchcube:thinking_fluid` |
| Pondering Fluid | `researchcube:pondering_fluid` |
| Reasoning Fluid | `researchcube:reasoning_fluid` |
| Imagination Fluid | `researchcube:imagination_fluid` |

---

## Prerequisites

### No prerequisites
Omit the field entirely.

### Single prerequisite
```json
"prerequisites": "yournamespace:other_research"
```

### AND all must be complete
```json
"prerequisites": {
  "type": "AND",
  "values": [
    "ns:research_a",
    "ns:research_b"
  ]
}
```

### OR any one must be complete
```json
"prerequisites": {
  "type": "OR",
  "values": [
    "ns:research_a",
    "ns:research_b"
  ]
}
```

### Nested prerequisites
AND and OR can be nested recursively:

```json
"prerequisites": {
  "type": "AND",
  "values": [
    "ns:research_a",
    {
      "type": "OR",
      "values": [
        "ns:research_b",
        "ns:research_c"
      ]
    }
  ]
}
```

---

## Recipe Pool

The `recipe_pool` is an array of recipe entries. When research completes, one entry is chosen by weighted random selection and imprinted onto the Drive.

### Plain string (weight = 1)
```json
"recipe_pool": [
  "researchcube:basic_circuit_recipe_1",
  "researchcube:basic_circuit_recipe_2"
]
```

### Weighted object
```json
"recipe_pool": [
  { "id": "researchcube:basic_circuit_recipe_1", "weight": 1 },
  { "id": "researchcube:basic_circuit_recipe_2", "weight": 3 }
]
```

You can mix plain strings and weighted objects. Plain strings default to weight 1.

If the Drive is already full when research completes, no recipe is imprinted and a warning is logged. If `recipe_pool` is absent, no recipe is imprinted on completion.

---

## Full Example

```json
{
  "name": "Basic Circuit",
  "description": "Fundamental logic pathways extracted from raw data.",
  "category": "circuits",
  "tier": "BASIC",
  "duration": 1200,
  "prerequisites": "researchcube:energy_handling",
  "item_costs": [
    { "item": "minecraft:iron_ingot", "count": 4 },
    { "item": "minecraft:redstone", "count": 2 }
  ],
  "fluid_cost": { "fluid": "researchcube:thinking_fluid", "amount": 1000 },
  "recipe_pool": [
    "researchcube:basic_circuit_recipe_1",
    { "id": "researchcube:basic_circuit_recipe_2", "weight": 3 }
  ]
}
```

---

## Related Pages

- [[Datapack Guide\|Datapack-Guide]] overview and reload instructions
- [[Drive Crafting Recipe Schema\|Datapack-Drive-Crafting-Recipe-Schema]] matching recipe JSON
- [[Example Datapack\|Datapack-Example-Datapack]] step-by-step walkthrough
- [[Research Tiers\|Research-Tiers]] valid tier names
- [[Fluid System\|Fluid-System]] valid fluid IDs
