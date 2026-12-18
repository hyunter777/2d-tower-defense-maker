# Endless Mode

An endless level plays its authored waves first and then keeps **generating** new waves – bigger, tougher and worth a little
more gold – until the player loses or an optional wave cap is reached. The generated waves come from an **Endless Rules**
asset (`EndlessRulesAsset`) linked to the level: an enemy pool with costs and weights, a budget that grows per wave, health
and bounty growth, boss waves and timing. Everything else about the level (paths, slots, towers, heroes, spells, economy
rules) is unchanged.

Generation is part of the simulation: it is deterministic, runs the same way in **Dry Run**, **Play Level** and a build, and
does not need any code.

![Defeat screen of an endless level: Reached wave 6, Best: wave 6, New best!](assets/images/endless-defeat.png)

## Set up an endless level

1. **Start from a playable level.** Any level with paths, build slots and towers works. Authored waves are optional; a short
   opening of one to three easy waves gives players time to build before the generated waves start.
2. **Create the rules.** Select the Level asset. At the bottom of its inspector, the **Endless** group has an **Endless Rules**
   field and a **Create Endless Rules** button. The button creates `<Level>_Endless.asset` next to the level and assigns it
   (one Undo step). Its pool is filled with every enemy your authored waves use (cost 1, weight 1), and the toughest of them
   (highest health) becomes the boss; without authored enemies, boss waves start switched off (`Boss Every` 0).
   You can also create the asset with **Create > 2D Tower Defense Maker > Endless Rules** and drag it into the field.
3. **Tune the pool.** Select the rules asset and give each enemy a `Cost` (roughly proportional to how hard it is), a
   `First Wave` (the wave number from which it may appear) and a `Weight`. Add a boss or two under `Bosses`.
4. **Preview.** With rules assigned, the Level inspector shows **Preview In Wave Timeline**. The Wave Timeline lists an
   **Endless** row under the authored waves; click it to see the next generated waves with their budget, unit count, health
   and bounty multipliers and enemy mix ([Preview in the Wave Timeline](#preview-in-the-wave-timeline)).
5. **Check.** **Tools > 2D Tower Defense Maker > Validate Project** reports problems in the **Endless** category, and
   **Tools > 2D Tower Defense Maker > Dry Run Level** adds an endless block to its report ([Test with Dry Run](#test-with-dry-run)).
6. **Play.** Press **▶ Play Level**. The HUD counts waves without a total, marks boss waves and shows the wave reached and the
   best wave on the result screen.

![Level inspector with the Endless group and the Create Endless Rules button](assets/images/level-inspector-endless.png)

Leave **Endless Rules** empty for a normal level. A level with endless rules is still a normal `LevelAsset`: it can be part of a
campaign, played with **Play Level**, exported with **Content JSON** and replayed from a command log.

## Endless Rules fields

**Create > 2D Tower Defense Maker > Endless Rules** (`EndlessRulesAsset`). Every field has a tooltip in the inspector.

**Pool** – a list of entries (`EndlessEnemyEntry`):

| Field | Default | Meaning |
|---|---|---|
| `Enemy` | – | Enemy asset spawned by this entry. Entries without an enemy are skipped. |
| `Cost` | 1 | Threat points this enemy takes from the wave budget (at least 1). |
| `First Wave` | 1 | Absolute wave number (authored waves included) from which the entry may be picked. |
| `Weight` | 1 | Relative chance among the entries that are unlocked and still affordable (above 0). |

**Budget**

| Field | Default | Meaning |
|---|---|---|
| `Base Budget` | 10 | Budget of the first generated wave. |
| `Budget Step` | 2 | Budget added per generated wave, before growth. |
| `Budget Growth` | 1.08 | Budget multiplier per generated wave (at least 1). |

**Scaling**

| Field | Default | Meaning |
|---|---|---|
| `Health Growth` | 0.06 | Health growth per generated wave, compounded (0.06 = +6 % per wave). |
| `Max Health Scale` | 0 | Upper limit of the health multiplier; 0 = no limit. |
| `Bounty Growth` | 0.02 | Bounty growth per generated wave, compounded (0.02 = +2 % per wave). |

**Bosses**

| Field | Default | Meaning |
|---|---|---|
| `Boss Every` | 5 | Every Nth generated wave is a boss wave; 0 = no boss waves. |
| `Bosses` | empty | Boss enemies, used in turn on boss waves. Required when `Boss Every` is above 0. |
| `Boss Count` | 1 | Bosses added to a boss wave. |

**Timing** (used for every generated wave)

| Field | Default | Meaning |
|---|---|---|
| `Spawn Interval` | 0.8 | Seconds between units of one entry. |
| `Entry Gap` | 1.5 | Delay after one entry before the next one on the same path. |
| `Auto Delay` | 25 | Seconds after the previous wave finished emitting before the wave starts by itself. |
| `Call Delay` | 5 | Seconds after the previous wave finished emitting before the player may call it early (clamped to `Auto Delay`). |
| `Early Gold Per Second` | 1 | Early-call reward per remaining second. The level's `Override Early Call Rate` still wins when it is on. |

**Cap**

| Field | Default | Meaning |
|---|---|---|
| `Max Waves` | 0 | Number of generated waves after which the level is **won** as usual. 0 = no cap: the level runs until the player loses. |

On the Level asset, the field is **Endless Rules** (`LevelAsset.endless`) in the **Endless** group. Enemies that appear only in
the pool or the boss list are registered with the level automatically; you do not need to add them to `Extra Templates`.

## How waves are generated

Generated waves are numbered after the authored ones. With `A` authored waves, the generated wave with index `i` (0 for the
first generated wave) is wave `A + i + 1`.

**Budget**

```
budget(i) = floor( (Base Budget + Budget Step × i) × Budget Growth ^ i )
```

**Unlocking.** An entry can be picked when its `First Wave` ≤ the wave number. `First Wave` counts authored waves too, so with
two authored waves the first generated wave is wave 3. If no entry is unlocked yet, the cheapest entry of the pool is used.

**Picking.** The generator repeatedly picks one unit by `Weight` among the unlocked entries whose `Cost` still fits the
remaining budget, and subtracts its cost, until nothing fits or the wave holds **300 regular units**. If even the first unit
does not fit, the wave gets one unit of the cheapest unlocked entry, so a generated wave is never empty.

**Bosses.** When `Boss Every` > 0, every generated wave whose number in the generated sequence (`i + 1`) is a multiple of
`Boss Every` is a boss wave: `Boss Count` bosses of the next enemy in `Bosses` are added after the regular units. The bosses
take turns – the first boss wave uses the first boss, the second boss wave the second, and so on, wrapping around. Bosses do
not cost budget and do not count toward the 300-unit limit.

**Entry paths.** Generated units enter only on **entry paths** – paths that no other path continues into (a path that is only
reached through a path transfer is never an entry). Each picked enemy type becomes one spawn entry with all its units, and the
entries are spread over the entry paths in turn, starting at a different path every wave, so a map with several entrances
sees pressure on all of them. Lanes are used round-robin. The boss entry goes to the path at index `i` modulo the number of
entry paths.

**Health and bounty.** Every unit of a generated wave, bosses included, spawns with

```
health × min( (1 + Health Growth) ^ i , Max Health Scale )      (no limit when Max Health Scale is 0)
bounty × (1 + Bounty Growth) ^ i
```

Both are rounded to whole numbers and never drop below the enemy's authored values. Authored waves are never scaled.

**Example** – the default values, counted from the first generated wave:

| Generated wave | Budget | Health | Bounty | Boss |
|---|---|---|---|---|
| 1 | 10 | ×1.00 | ×1.00 | |
| 2 | 12 | ×1.06 | ×1.02 | |
| 3 | 16 | ×1.12 | ×1.04 | |
| 4 | 20 | ×1.19 | ×1.06 | |
| 5 | 24 | ×1.26 | ×1.08 | ✓ |
| 6 | 29 | ×1.34 | ×1.10 | |
| 7 | 34 | ×1.42 | ×1.13 | |
| 8 | 41 | ×1.50 | ×1.15 | |
| 9 | 48 | ×1.59 | ×1.17 | |
| 10 | 55 | ×1.69 | ×1.20 | ✓ |

With a pool of cost-1 enemies a budget of 24 means 24 units; with a mix of cost-1 and cost-3 enemies it is fewer, tougher
units. Raise `Budget Growth` for a steeper curve, or set `Max Health Scale` (for example 4) so late waves grow in numbers
rather than in health.

**Timing.** Every generated wave uses `Auto Delay`, `Call Delay` and `Early Gold Per Second` from the rules, so the player can
call it early just like an authored wave. The simulation keeps only the next generated wave ready, so an endless run costs no
more memory at wave 100 than at wave 5.

### Wave cap and stars

| `Max Waves` | Ends with | Stars |
|---|---|---|
| 0 (no cap) | Defeat only – the run continues until the player has no lives left | Never: the level cannot be won |
| N > 0 | Victory after wave `A + N` (or defeat earlier) | As for any level, from the level's `Victory Rating` |

An uncapped endless level in a campaign therefore never earns stars. **Project Check** warns when a campaign entry with
`Counts Toward Stars` points at one; turn that option off for the entry, or give the rules a cap.

## Best wave

The result screen of an endless level shows the wave the player reached and the best wave so far:

- **Defeat** (any endless level): **Reached wave N** in place of the stars, **Best: wave M**, and **New best!** when this run
  beat the record.
- **Victory** of a capped level: the stars as usual, with **Reached wave N · Best: wave M** below them.

Where the best wave is kept depends on how the level is played:

| Played | Stored in | Notes |
|---|---|---|
| In a campaign (a flow such as the Demo sample's) | The save slot: `bestWave` of the level's record (profile format version 3) | `CampaignProgress.GetBestWave(key)` and `RecordBestWave(key, wave)`. The record is kept on defeat as well as on victory and only grows. Saves from earlier versions open with a best wave of 0. |
| Outside a campaign (a level scene, **Play Level**) | `TDMakerRecords/level-records.json` in the save folder | Written by `GameHud` when **Record Local Best Wave** is on (default). The key is the Level asset's name. |

The local record file lives in the same folders as the saves ([Where saves live](campaign.md#where-saves-live)): in a build
under `Application.persistentDataPath`, in the editor under the project's editor save folder, and for **Play Level** in its
`PlayLevel/` subfolder, so test plays never change the real record. An unreadable file is moved aside as `.bad` and a file
from a newer version is left untouched, as with save slots.

- **A campaign flow wins.** When your flow script calls `GameHud.SetEndlessBest(best)` (the Demo sample does this when a level
  starts), the HUD shows that value and does not write the local file. The campaign flow records the result itself with
  `progress.RecordBestWave(key, sim.State.WaveNumber)` and saves the slot.
- Renaming the Level asset starts a new local record; two level assets with the same name share one.
- Turn off **Record Local Best Wave** on the `GameHud` to keep your own records instead (`LocalLevelRecords` is the store the
  HUD uses; `new LocalLevelRecords(path)` opens a file of your choice).

## HUD

- **Wave counter:** `Wave 3 / 12` for a capped endless level (authored plus capped generated waves), `Wave 23` without a cap.
- **Boss waves:** while a generated boss wave runs, a red skull follows the wave number.
- **Wave call:** the entrance buttons and their tooltip work for generated waves too. The tooltip title is
  **Call wave N** (no total without a cap), lists the coming enemies and adds **Boss wave!** and **Enemies have +N% health**
  when they apply.
- **Scripting:** `Simulation.IsEndless`, `TotalWaves` (0 without a cap), `HasNextWave` (always true without a cap) and
  `CurrentEndlessWave` (budget, multipliers and boss flag of the running generated wave). `TDGameEvents` reports
  `TotalWaves` 0 in its wave-started event for an uncapped level, and with `Intense On Last Wave` (on by default) the music
  player keeps the intense loop for every generated wave of an uncapped level.

## Preview in the Wave Timeline

Open **Tools > 2D Tower Defense Maker > Wave Timeline** on the level (or press **Preview In Wave Timeline** in the Level
inspector). Under the authored waves, the list ends with an **Endless** row (`generated · until defeat`, or `generated · N
more waves` with a cap). Clicking it shows **Endless (generated)**: one row per generated wave with the wave number, a
**BOSS** tag, the budget, the unit count, the health and bounty multipliers and the number of each enemy.

![Wave Timeline showing the generated endless waves with budgets, multipliers, boss tags and enemy counts](assets/images/wave-timeline-endless.png)

The **Endless Preview** panel on the right has:

- **Seed** – the generation seed. It starts at the seed of the **Simulation Runner** in the open scene, so the preview shows
  the waves the scene will play. **Use Scene Seed** sets it again.
- **Waves shown** – **−** / **+** in steps of 5, from 1 to 50 (10 by default). With a cap, the preview stops at the last wave.
- **Refresh**, a summary of the rules (budget, health and bounty growth, boss cadence) and **Select Endless Rules**.

The preview is read-only: change the rules asset and the table follows. It uses the same generator as the game, so for the
same seed it shows exactly the waves that will be played. A runner with **Randomize Seed** on plays different waves every run.

## Test with Dry Run

**Tools > 2D Tower Defense Maker > Dry Run Level** plays endless levels too. A capped level runs to its cap (or defeat); an
uncapped level stops after its authored waves plus 30 generated waves, or at defeat. Each pass adds an endless block:

```
    Endless: reached wave <N> (generated <K>), <end reason>
      wave <n>: budget <B>, units <U>, health x<H>, bounty x<G>[, boss]
```

The end reason is `defeat`, `cap` (the level's own cap was won) or `cap of Dry Run`, and up to ten generated waves are listed.
The fortified and budget passes tell you roughly how far a strong and a careful player get; compare them when you change the
budget or growth values. Reports of non-endless levels are unchanged.

## Project Check

The **Endless** category of **Project Check** reports:

| Severity | Problem |
|---|---|
| Error | The pool is empty; a pool entry is empty, has no enemy, a cost below 1 or a weight that is not positive. |
| Error | Boss waves are on (`Boss Every` > 0) but `Bosses` is empty. |
| Error | `Call Delay` is greater than `Auto Delay`; `Spawn Interval` is not positive. |
| Warning | No pool entry unlocks at the first generated wave (every `First Wave` is later); the generator falls back to the cheapest entry. |
| Warning | A campaign counts an uncapped endless level toward stars; its stars can never be earned. |
| Note | The level has no authored waves; every wave is generated. |

## Determinism and replays

- The generator uses its own random stream made from the simulation seed and the wave index. It never reads or advances the
  game's random numbers, so the same seed and the same rules always give the same waves, whatever the player does.
- The endless rules are part of the level's content fingerprint, so a command log recorded with other rules is refused
  instead of replaying differently ([Determinism and Replay](determinism-and-replay.md)). Levels without endless rules keep
  the fingerprint and save stamp they had in 1.2.
- **Content JSON** exports and imports Endless Rules assets and the level's reference to them like any other maker asset.

## Tips and limits

- **Same seed, same waves.** Use a fixed runner seed for a "daily challenge" style level, or **Randomize Seed** for a new run
  every time.
- **Uncapped endless gives no stars.** Use a cap when the level should be winnable, or keep it outside the star count.
- **300 regular units per wave** at most, plus the bosses. Very high budgets with cost-1 enemies reach the limit; raise the
  costs of your enemies instead so late waves stay readable and fast. See also [Performance](performance.md).
- Stagger `First Wave` values (for example 1, 4, 7, 10) so new enemy types arrive over time; the sample does this.
- Bosses rotate in list order; list the same boss twice to make it come more often.
- The Crossroads Endless sample (`Samples/Endless`) is a complete example – see the [Sample gallery](samples.md#crossroads-endless).
