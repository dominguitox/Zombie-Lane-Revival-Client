# Mission objective semantics (working register)

**Status:** first static-analysis pass.
**Scope:** objective counter conditions and their progress events in the supplied
Java client port. This is not a claim about the original game's undocumented
implementation, nor a runtime-completability audit.

This register records what the client code does with the numeric fields in
`missions.json`. It is intended to support a future global mission format,
validator, and editor. Do not replace legacy numeric IDs with guessed names.

## Evidence labels

- **Code-observed** — behavior follows from a reader, comparison, poll, or
  progress-emission call in this source tree.
- **Data-observed** — a value occurs in the extracted mission catalog, but its
  full meaning is not established by the client code inspected so far.
- **Unresolved** — the port has no named definition or the observed behavior
  does not establish what the value means to designers.

“Code-observed” means observed in this Java port only. It does not independently
confirm original-game behavior.

## The objective condition is a four-part key

An objective condition is:

```text
(counterTypeId, subtypeId, valueId, target)
```

The first three fields select progress events; `target` is the amount of
progress required.

`MissionManager.updateCounter(type, value, amount)` supplies subtype `-1`.
The four-argument overload supplies all three matching fields. An event advances
an objective only when type, subtype, and value match exactly, except that
`buyOrPickup` type `2582` accepts either event type `2518` (buy) or `2480`
(pick-up), while still requiring the configured subtype and value to match.

**Important:** `80` is frequently emitted as an “any” category, but the matcher
does not treat it as a wildcard. An objective must itself contain `valueId: 80`
to match an event whose value is `80`. Similarly, `-1` is not a general
wildcard for normal progress matching.

For positive targets, the objective reaches its goal when its counter is at
least the target. For target zero or less, any positive counter is enough.
Purchased objectives also count as complete. A mission completes only when all
its objectives are complete.

## Confirmed tuple patterns

| Counter type | Observed event tuple meaning | Evidence |
| ---: | --- | --- |
| `78` `killZombieWith` | Subtype is emitted as actor/weapon category or ID: player character, weapon ID/subtype, `118` when the actor was hired, or `2661` for a crafted weapon. Value is zombie item ID, zombie subtype, or `80`. | `AttackAction.updateCounters()` |
| `95` `killZombie` | Subtype `-1`; value is zombie item ID, zombie subtype, or `80`. Emitted when a zombie dies. | `AttackAction.updateCounters()` |
| `2593` `killZombieAt` | Subtype is the current area name ID; when that ID is `2514`, the code additionally emits subtype `1926`. Value is zombie item ID, zombie subtype, or `80`. | `AttackAction.updateCounters()` |
| `2658` `killZombieAtNeighborWith` | Emitted for kills in area type `2` using a crafted weapon. Subtype is weapon ID or weapon subtype; value is zombie item ID or `80`. Despite the name, the source condition is area type `2`; do not infer broader behavior from the label. | `AttackAction.updateCounters()` |
| `2489` `hitZombie` | Subtype `-1`; value is zombie item ID, zombie subtype, or `80`. Emitted when an attack hits a still-alive zombie. | `AttackAction.updateCounters()` |
| `112` `clear` | Subtype `-1`; value is cleared item ID, item subtype, or `80`. | `LootAction` |
| `2513` `clearAt` | Subtype is area name ID; area `2514` additionally emits `1926`. Value is cleared item ID, item subtype, or `80`. | `LootAction` |
| `2553` `clearWith` | Subtype is the acting avatar's character ID; value is cleared item ID, item subtype, or `80`. | `LootAction` |
| `2495` `repair` | Subtype `-1`; value is repaired item ID, item subtype, or `80`. | `LootAction` |
| `2533` `repairWith` | Subtype is the acting avatar's character ID; value is repaired item ID, item subtype, or `80`. | `LootAction` |
| `2597` `repairAt` | Subtype is area name ID; area `2514` additionally emits `1926`. Value is repaired item ID, item subtype, or `80`. | `LootAction` |
| `2498` `harvest` | Subtype `-1`; value is harvested item ID, item subtype, or `80`. | `FarmingAction` |
| `2507` `harvestAt` | Subtype is area ID; value is harvested item ID, item subtype, or `80`. | `FarmingAction` |
| `2561` `harvestWith` | Subtype is the acting avatar's character ID; value is harvested item ID, item subtype, or `80`. | `FarmingAction` |
| `123` `visit` | Subtype `-1`; value is the visited profile type or `80`. Both neighbor-area and Rob-area completion paths emit it. | `AreaNeighbor`, `AreaRob` |
| `3860` `visitArea` | Subtype `-1`; value is the visited area's setup/name ID or `80`. | `Area` |
| `118` `hire` | Subtype `-1`; the observed successful hire event uses value `80`. The catalog's two hire objectives both use that value. | `HUDEdit.hireAccepted()` |
| `2546` `tradeCollection` | Subtype `-1`; value is the collection ID or `80`. Emitted on the trade action. | `HUDItemCollection` |
| `2704` `acceptMission` | Subtype `-1`; value is accepted mission ID or `80`. | `Mission.accept()` |
| `2895` `openMission` | Subtype `-1`; value is the opened mission ID. | `HUD` |
| `2518` `buy` | The player profile emits item ID, item type, and item subtype as values, plus the amount bought. Subtype is `-1`. | `PlayerProfile` |
| `2582` `buyOrPickup` | Uses the same configured subtype/value as either a buy (`2518`) or pick-up (`2480`) event. | `Counter.isValidUpdate()` |
| `2480` `pickUp` | Subtype `-1`; value may identify an item/resource, item subtype, or `80`, depending on the loot path. Resource-specific pickup calls include coins `9`, stone `11`, and food `13`. | `LootReward` |
| `2491` `collect` | Subtype `-1`; inventory additions emit item ID, item type, item subtype, or `80`; resource collection paths also emit currency IDs such as `9`, `11`, and `13`. `amount` can exceed one. | `Inventory`, `PlayerProfile` |
| `2493` `construct` | Subtype `-1`; value is constructed item ID or `80`. | `ConstructAction` |
| `2520` `complete` | Subtype `-1`; value is the construction item ID. | `WindowFinishConstruction` |
| `2526` `craft` | Subtype `-1`; value is crafted item ID, item type, item subtype, or `80`. | `HUDCraftingSlot` |
| `2528` `upgrade` | Subtype `-1`; value is upgraded item ID or `80`. | `WindowCrafting` |
| `2504` `sellAdult` | Subtype `-1`; value is sold item ID or `80`. | `WindowSellItem` |
| `2500` `move` | Subtype `-1`; value is moved item ID, item type, item subtype, or `80`. | `HUDEdit` |
| `128` `farm` | Subtype `-1`; value is farmed item ID, item subtype, or `80`. | `HUDEdit` |
| `2291` `cleanUp` | Subtype `-1`; the observed cleanup paths emit value `80`. | `WindowWitheredCrops`, `FarmingAction` |
| `2714` `hitByZombie` | Subtype `-1`; the observed player-hit path emits value `80`. | `PlayerCharacter` |
| `2971` `alertZombie` | Subtype `-1`; the observed alert path emits value `80`. | `IsometricScene` |
| `2733` `centerCamera` | Subtype `-1`; the observed camera-center path emits value `80`. | `IsometricScene` |
| `2541` `completeAchievement` | Subtype `-1`; value is the completed achievement objective ID or `80`. | `Achievement` |
| `3864` `collectItem` | Subtype `-1`; a non-repair loot action emits item ID, item subtype, or `80` when the loot is no longer alive. | `LootAction` |
| `2476` `outOf` | Subtype `-1`; the observed exhaustion event emits value `107` (energy) and `80`. The latter is a separate explicit event, not matcher wildcard behavior. | `PlayerProfile` |
| `2963` `energyFromItem` | Subtype `-1`; the observed energy-from-item route emits value `80` and the amount of energy. | `PlayerProfile` |
| `2885` `connectivity` | Subtype `-1`; observed connection-dialog path emits value `80`. | `WindowNpcDialog` |
| `2887` `connectivityReminder` | Subtype `-1`; observed connection-reminder path emits value `80`. | `WindowNpcDialog` |

## Polled objectives

These objective types do not need a matching game event. `Counter.logicUpdate()`
polls their current state roughly every 500 ms:

| Type | What the port reads | Meaning of `valueId` |
| ---: | --- | --- |
| `2341` `customize` | Whether the active avatar currently wears the configured item group (`1` or `0`). | Avatar item-group ID. |
| `2516` `have` | Current profile resource or inventory count. | `7` cash, `9` coins, `11` stone, `13` food, `107` energy; otherwise item ID. |
| `2642` `haveSubtype` | Current inventory count for an item subtype. | Item subtype ID. |
| `2571` `wait` | Whole elapsed minutes since the timer began. | Not used to select the polled count; the target is the required minutes. |
| `6048` `completeMission` | Whether the mission named by the value is complete. | Mission ID. **Caveat:** the inspected code treats an unresolved mission ID as complete. |

For `have` and `haveSubtype`, subtype is normally `-1`. Polling behavior is
implemented in `Counter.logicUpdate()`.

## When events count

The dispatcher first updates the manager-wide list of objectives whose
`resetCounter` flag is false; it also dispatches to active missions. Within an
active mission, the event-update path only updates objectives whose
`resetCounter` flag is true. Thus a non-reset objective may accumulate event
progress before its mission is active. Polled objectives have their own logic
update path; do not assume event dispatch alone describes their lifecycle.
Source: `MissionManager.updateCounter()` and `Mission.updateCounters()`.

## Cataloged types needing more investigation

| Type | Current understanding | Why it remains open |
| ---: | --- | --- |
| `90` `killZombieWithCrafted` | Named constant exists in `Counter`. | No objective using it appears in the baseline catalog, and no matching emitter was found in the searched `src/game-ios` tree. |
| `2482` `pickUpCombo` | The opening tutorial has a target-zero objective; `HUDCombo` emits it when a combo is picked up. | The target-zero rule means the first positive increment completes it; the apparent zero target is not a “do nothing” condition. Runtime behavior still needs verification. |
| `3287` (unmapped) | `HUDCombo.changeLevel()` emits this type on level changes, with values `80`, `-1`, `3306`, or `3288` for levels 1–2, 3, and 4. The baseline has one objective: mission `3270`, value `3306`, target `1`. | The type has no named `Counter` constant, and the meanings of `-1`, `3306`, and `3288` are not defined in the inspected code. This does establish a likely level-3 combo objective, but not the original intended wording/semantics. |
| `100` `consume` | Emitted when an item is consumed; observed values are item ID, item type, or `80`. | Only one baseline objective uses it; subtype/value combinations and whether all consumption paths emit progress need broader checking. |
| `2491` `collect` vs. `3864` `collectItem` | Both are emitted from item/resource acquisition paths. | Their intended design distinction is not yet established; do not merge them based on their labels. |
| `2885` / `2887` connectivity | Both are emitted by NPC connection-dialog code. | The source shows dialog callbacks, but does not yet prove that these are campaign objectives or that the checks work without network access. |

## What this means for a future editor

1. Present a condition as a structured tuple, not as four unrelated number
   boxes.
2. Resolve IDs contextually: `valueId` can mean an item, subtype, mission,
   area, resource, collection, or event-specific category depending on the
   counter type.
3. Show the raw ID beside any friendly label; unknown IDs must remain editable
   and round-trip unchanged.
4. Validate references and tuple compatibility, but distinguish hard errors
   (such as a missing required definition) from warnings (such as an
   undocumented sentinel).
5. Keep source evidence and confidence separate from designer-facing
   descriptions. A string such as `killZombieAtNeighborWith` is a code label,
   not proof of its complete design meaning.

## Source map

- Counter matching and polling:
  [`Counter.java`](../../src/game-ios/com/dchoc/idead/missions/Counter.java)
- Objective JSON loading, purchase state, and completion:
  [`MissionObjective.java`](../../src/game-ios/com/dchoc/idead/missions/MissionObjective.java)
- Mission completion and objective aggregation:
  [`Mission.java`](../../src/game-ios/com/dchoc/idead/missions/Mission.java)
- Counter dispatch:
  [`MissionManager.java`](../../src/game-ios/com/dchoc/idead/missions/MissionManager.java)
- Representative progress emitters:
  [`AttackAction.java`](../../src/game-ios/com/dchoc/idead/actions/AttackAction.java),
  [`LootAction.java`](../../src/game-ios/com/dchoc/idead/actions/LootAction.java),
  [`FarmingAction.java`](../../src/game-ios/com/dchoc/idead/actions/FarmingAction.java),
  [`Inventory.java`](../../src/game-ios/com/dchoc/idead/player/Inventory.java),
  [`HUDCombo.java`](../../src/game-ios/com/dchoc/hud/HUDCombo.java)
- Extracted condition tuples:
  `servidor/data/missions.json` (separate repository; baseline extraction).
