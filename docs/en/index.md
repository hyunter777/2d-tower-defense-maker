# 2D Tower Defense Maker

A Unity 6 toolkit for building **tower defense** games in 2D (URP): enemies follow authored paths, the player builds towers on fixed slots, barracks soldiers physically block enemies, a controllable hero fights on the road, and spells, status effects and an economy tie it together.

2D Tower Defense Maker is split into a deterministic, engine-independent **simulation core** and a Unity **view/authoring layer**, plus a set of **editor tools** for paths, waves and upgrade trees.

## Create your game first

The **Maker** is the reusable runtime and authoring tools. The **Samples** add-on is a separate, optional reference game with its own art, balance and campaign. Install the Maker, open the **Project Overview** hub, press **New Level**, and use **Fresh starter assets** to create independent content in `Assets/TDMakerContent/`. Browse the sample game only when you want an example. [See the package boundaries and installation order](package-layout.md).

## Features

**Gameplay (simulation core)**

- Fixed-tick simulation (30 Hz by default), deterministic for a given seed and input stream; command recording and replay.
- Paths with any number of parallel **sub-lanes**; entry/exit markers; lane selection per spawn (fixed, round-robin, random).
- **Linked paths**: roads that join, and caves or doors where enemies disappear and come out elsewhere ([Caves, doors and joined roads](path-links.md)).
- Wave timeline model: waves → groups (per path, start delay) → spawn entries (count, interval, delays, alternating enemy types).
- Early wave calls with a gold reward and optional spell-cooldown credit.
- **Endless mode**: after the authored waves, deterministic generated waves from an enemy pool and budget, with health and bounty growth, boss waves, an optional wave cap and a saved best wave ([Endless mode](endless.md)).
- Tower families with **branching upgrades** (any tier can list several next tiers) and **purchasable ability ranks**.
- **Barracks** that keep a squad of soldiers alive, respawn them and let the player move the rally point; soldiers block enemies.
- **Heroes** with experience, levels, skills (auto-unlock or spend-points), respawn and click-to-move.
- **Spells** (reinforcements, area strikes, lingering areas) with cooldowns, unlock waves and shared target-point validation.
- **Attack timing**: a delay before the shot or strike, and bursts of several shots ([Attack timing](authoring.md#attack-timing-delay-and-bursts)).
- Damage kinds: physical, magical, true, explosion, electric, poison; **armor / magic resist** as fractional reductions; pierce; area falloff.
- **Status effects**: slows, stuns, damage over time, healing over time, shields, armor shifts, damage multipliers, range/attack/blocking/targeting modifiers; ranks, families, stacking rules, immunities.
- **Mechanic library**: chain and multi-target attacks, impact payloads, damage/healing pulses, tag filters, traps and automatic mine fields, channelled beams, reflection/life steal, companions and on-site revival (same-unit returns, successors and body raising).
- Five target priorities per tower (First, Last, Strongest, Weakest, Closest), switchable at runtime.
- One range rule everywhere: an ellipse with horizontal radius `r` and vertical radius `k·r`, used for checks *and* display.
- Extension points: custom systems, custom per-entity data, target selectors, damage hooks, ability actions, commands and events.
- No per-tick allocation in the core after startup; fixed-capacity pools.

**Unity layer**

- ScriptableObject authoring for enemies, towers, soldiers, heroes, projectiles, status effects, spells, wave sets and levels.
- Scene authoring components for paths and build slots.
- `SimulationRunner` (fixed-step clock, capacities, built-in command recording and replay, template decorators), pooled entity views with interpolation, placeholder primitive sprites (no art required to start); turret tower views that aim at their target, fire from a muzzle point and recoil ([Turret towers](presentation.md#turret-towers)); side, back and front pictures for towers and units ([Directional art](presentation.md#directional-art)).
- Production TextMesh Pro/uGUI `GameHud` for PC mouse and keyboard, themeable with a `HudTheme` asset and replaceable English/Korean string tables; damage numbers, pooled VFX and audio hooks, camera controller, player settings, mechanic feedback (chain arcs, pulse rings, shield bubbles).
- Works with the Input System package or the legacy Input Manager.

**Editor tools**

- Project Overview hub with **Overview**, **Content**, **Project Check** and **Samples** pages (content counts, content browser, project check) and the New Level wizard; Map Editor with map backgrounds, curve paths, build slots, snapping and previews.
- Unit Workshop: every unit, projectile and effect in one window – presets, animation preview, mechanic cards, bulk frame registration, computed values and a headless sandbox.
- Wave Timeline window.
- Upgrade Tree window.
- Inspectors with computed stats (DPS vs. armor, effective HP, investment and refunds, range ellipse).
- Project Validator and headless Dry Run.
- Campaign: a world map asset with level points and unlock rules (previous level, required levels, star gates, side branches), progress with best stars and a star total, three save slots (JSON files with versioned migration, atomic writes and kept backups; an optional PlayerPrefs-backed store), and ready-made world map and save slot screens with a map editor in the inspector.
- Permanent star-upgrade shop: six sample tracks, ordered purchases, saved ranks, Undo/Reset and deterministic battle snapshots.
- One-click sample content generator: five sample levels (one endless, one with a cave and joined roads) and a complete playable sample flow with title, save slots, world map, pause and result screens.

## A workflow built around your game

![Maker Project Overview: content cards, the content browser and links to every editor](assets/images/welcome.png)

Start with your own content, then use the [New Level wizard](editor-tools.md), [Unit Workshop](editor-tools.md) and [Map Editor](editor-tools.md) to author and validate it. The complete sample game is optional.

## Requirements

| Item | Value |
|---|---|
| Unity | **6000.0 LTS** or newer |
| Render pipeline | Universal Render Pipeline (2D renderer), URP 17.x |
| Packages | URP, 2D Sprite and uGUI 2.0 (includes TextMesh Pro). Import TMP Essential Resources once in the buyer project; they are not redistributed. Input System is optional. |
| Platform | Developed for PC (mouse and keyboard). The core has no platform dependencies. |

## Folder layout

```
Assets/TDMaker/
  Runtime/Core/     TDMaker.Core   – pure C# simulation (no UnityEngine references)
  Runtime/Unity/    TDMaker.Unity  – authoring assets, scene components, runner, views, HUD
  Editor/           TDMaker.Editor – editor windows, inspectors, validator, dry run, sample generator
  Samples/Basic/    Ready-to-play sample scene and its data assets
  Samples/Crossroads/ Second level: three merging entrances, a flying route, two heroes
  Samples/WindingPass/ Third level: one long road, armored and magic-resistant waves, mortar branches, a boss
  Samples/Endless/  Crossroads with generated waves
  Samples/HollowHill/ A cave through a hill and a road that joins behind it
  Samples/Demo/     Playable demo flow (title, save slots, world map of the sample campaign, pause and result screens)
  Samples/Extending/ Compiled extension examples (custom system, data, selector, damage hook, action, command)
  Documentation/    Online documentation links and third-party notices
```

Namespaces: `TDMaker.Core.*`, `TDMaker.Unity.*`, `TDMaker.Editor.*`. Global menus live under **Tools > 2D Tower Defense Maker**, asset creation under **Assets > Create > 2D Tower Defense Maker**.

## Where to start

1. [Quick Start](quick-start.md) – build your own level or explore the optional samples (or the whole demo: `Samples/Demo/DemoSample.unity`), then build a first level with the New Level wizard in about 5 minutes (and see how it is made by hand).
2. [Concepts](concepts.md) – how the simulation works (ticks, ranges, targeting, damage, economy).
3. [Authoring Reference](authoring.md) – every asset and scene component, field by field.
4. [Editor Tools](editor-tools.md) – path editor, Unit Workshop, Wave Timeline, Upgrade Tree, Validator, Dry Run.
5. [Mechanic Library](mechanics.md) – the built-in mechanic library (chains, multi-target, knockback, pulses, healing, shields, combat modifiers).
6. [Presentation](presentation.md) – HUD, themes, typography, languages, VFX/audio hooks, camera and settings.
   [Campaigns, Progress and Saves](campaign.md) – campaign asset and world map, level progress and stars, save slots and the permanent upgrade shop.
7. [Extending the Framework](extending.md) – adding your own systems, data, targeting, damage rules, abilities and commands.
8. [Determinism and Replay](determinism-and-replay.md), [Performance](performance.md), [FAQ](faq.md), [Changelog](changelog.md).
9. [Support and licenses](support-license.md) – troubleshooting information, third-party notices and included font licenses.
