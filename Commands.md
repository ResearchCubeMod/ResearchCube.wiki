# Commands Reference

ResearchCube provides the `/researchcube` admin command for managing research progress and drives. All subcommands require **OP level 2**.

Tab completion is available for all player and research arguments.

---

## `/researchcube unlock <player> <research> [force]`

Unlocks a single research for the specified player.

**Arguments:**

| Argument | Type | Required | Description |
|----------|------|----------|-------------|
| `player` | Player selector | Yes | The target player (e.g., `@s`, `Steve`) |
| `research` | Resource location | Yes | The research ID (e.g., `researchcube:advanced_processor`) |
| `force` | Boolean | No (default: `false`) | If `true`, bypasses prerequisite checks |

**Behavior:**
- Without `force`, the command checks that all prerequisites for the research are satisfied. If they are not, the command fails with an error.
- With `force` set to `true`, the research is unlocked regardless of prerequisite state.
- Fails if the player has already completed the specified research.

**Examples:**
```
/researchcube unlock Steve researchcube:basic_circuit
/researchcube unlock @s researchcube:advanced_processor true
```

---

## `/researchcube unlockAll <player>`

Unlocks all registered research for the specified player.

**Arguments:**

| Argument | Type | Required | Description |
|----------|------|----------|-------------|
| `player` | Player selector | Yes | The target player |

**Behavior:**
- Iterates through every research definition loaded from datapacks and marks them all as completed.
- Skips any research already completed (no duplicates).
- Reports how many new researches were unlocked.

**Examples:**
```
/researchcube unlockAll @s
/researchcube unlockAll Steve
```

---

## `/researchcube lock <player> <research>`

Locks (removes completion of) a specific research for the specified player.

**Arguments:**

| Argument | Type | Required | Description |
|----------|------|----------|-------------|
| `player` | Player selector | Yes | The target player |
| `research` | Resource location | Yes | The research ID to lock |

**Behavior:**
- Removes the research from the player's completed set.
- Fails if the player has not completed the specified research.
- Does **not** cascade — locking a prerequisite does not automatically lock dependent research.

**Examples:**
```
/researchcube lock Steve researchcube:basic_circuit
/researchcube lock @s researchcube:advanced_processor
```

---

## `/researchcube getDrive <player> <research>`

Gives the target player a drive of the correct tier for the specified research, with all recipes from the research's recipe pool imprinted on it. Also marks the research as completed.

**Arguments:**

| Argument | Type | Required | Description |
|----------|------|----------|-------------|
| `player` | Player selector | Yes | The target player |
| `research` | Resource location | Yes | The research ID |

**Behavior:**
- Creates a new drive item matching the research's tier (e.g., a Basic research gives a Reclaimed drive).
- Imprints **all** recipes from the research's weighted recipe pool onto the drive.
- Marks the research as completed for the player.
- If the player's inventory is full, the drive is dropped at their feet.

**Tier-to-Drive mapping:**

| Research Tier | Drive Item |
|---------------|-----------|
| Unstable | Metadata Unstable |
| Basic | Metadata Reclaimed |
| Advanced | Metadata Enhanced |
| Precise | Metadata Elaborate |
| Flawless | Metadata Cybernetic |
| Self-Aware | Metadata Self-Aware |

**Examples:**
```
/researchcube getDrive @s researchcube:basic_circuit
/researchcube getDrive Steve researchcube:advanced_processor
```

---

## `/researchcube addToDrive <research> [force]`

Adds the recipes from the specified research to the drive currently held in the command executor's main hand.

**Arguments:**

| Argument | Type | Required | Description |
|----------|------|----------|-------------|
| `research` | Resource location | Yes | The research ID whose recipes to add |
| `force` | Boolean | No (default: `false`) | If `true`, bypasses tier matching check |

**Behavior:**
- The executor must be holding a drive item in their main hand.
- Without `force`, the drive's tier must exactly match the research's tier.
- With `force` set to `true`, recipes are added regardless of tier mismatch.
- Duplicate recipes are not added (if a recipe is already on the drive, it is skipped).
- Reports how many recipes were added.

**Examples:**
```
/researchcube addToDrive researchcube:basic_circuit
/researchcube addToDrive researchcube:advanced_processor true
```

---

## `/researchcube help`

Displays an in-game summary of all available subcommands with brief descriptions.

**Examples:**
```
/researchcube help
```

---

## Notes

- **Team sharing:** If team sharing is enabled in the mod config, research progress is shared across scoreboard team members. Commands that target a player will affect the team's shared progress pool.
- **Datapack research:** Commands work with all research loaded from datapacks, including custom research from modpacks.
- **Tab completion:** Research IDs support tab completion from all currently loaded research definitions.
