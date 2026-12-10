# Scripting

2D Tower Defense Maker is data first: most games need no C# at all. When a rule of your own is needed, the maker is built to take it – your code plugs in at a documented point, travels with the data, and is versioned like the rest of the package. This page is the map of those points and the rules every extension follows. Ready-made examples are in [Scripting recipes](recipes.md); the older, deeper walkthrough of the individual interfaces is [Extending the Framework](extending.md).

Everything on this page is public API in `TDMaker.Core` and `TDMaker.Unity`, kept stable for the 1.x line (see [API stability](#api-stability)).

## Where your code attaches

There are two ways to install custom logic. The first one is the one to reach for:

| Way | How | Runs in |
|---|---|---|
| **Simulation module** (preferred) | A `SimulationModuleAsset` subclass, listed in the level's **Scripting > Modules** (`LevelAsset.modules`) or in the project-wide set | The runner (Play mode and every game start), **Dry Run**, the Unit Workshop sandbox and the upgrade-shop preview – every path that creates a simulation installs the same list |
| Scene component (still supported) | A `MonoBehaviour` that registers its extensions from `SimulationRunner.SimulationStarted` and changes templates with `SimulationRunner.AddTemplateDecorator` | Only the scene it is in: Play mode. Dry Run, the sandbox and Play Level's temporary scene never run scene components |

Both are supported and unchanged from earlier versions. A module is the only form that survives the editor's data-driven runs, which is why the sample recipes are modules: what Dry Run predicts is what the game does.

- **Module install order is fixed**: the project set first (`Assets/Resources/TDMakerModules.asset`), then the level's own list, each in list order, duplicates removed. Installation happens right after the simulation is created – before the first tick, before heroes are spawned, and before the runner raises `SimulationStarted`.
- **A module cannot change a baked template.** `Install` runs after `LevelAsset.Bake`. Template changes belong in a `TemplateExtensionAsset` on the entity asset (Inspector, no scene) or in a scene template decorator.
- **Project-wide defaults**: **Create > 2D Tower Defense Maker > Simulation Module Set (Project Default)** writes `Assets/Resources/TDMakerModules.asset` (that path is the only one the loader reads). Levels opt out with **Use Project Modules** off.

Creating the class: **Create > 2D Tower Defense Maker > Scripting > Simulation Module** (and the nine other kinds below) writes a commented, compiling skeleton with the right overrides and a `[CreateAssetMenu]` entry. Rename the file/class, then create the asset from the field itself or from **Create > 2D Tower Defense Maker > Custom ▸ …**.

## The extension points

### The six hook families

Hooks are the way to change or observe what the simulation already does. `Before…` receives a mutable context and may adjust values or set `Cancelled`; `After…` only observes, and does not run for a cancelled operation. Hooks run in registration order, never allocate, and are installed from a module (`Install`) or a scene handler – before the first tick.

| Family | Register with | `Before…` context | What you control |
|---|---|---|---|
| Economy | `sim.RegisterEconomyHook` | `GoldChangeContext`: `Amount`, `Reason`, `EntityId`, `Cancelled` | Any gold delta: build, upgrade, ability purchase, sell refund, kill bounty, leak bounty, early-call reward, `AddGold` from your own code |
| Spawn | `sim.RegisterSpawnHook` | `SpawnContext`: `TemplateId`, `PathIndex`, `Lane`, `WaveNumber`, `Origin`, `Cancelled` | Which enemy a wave (or a summon) spawns, where, whether at all |
| Tower actions | `sim.RegisterTowerHook` | `TowerActionContext`: `Action` (`Build` / `Upgrade` / `Sell`), `Slot`, `TowerId`, `TemplateId`, `Gold`, `Cancelled` | Building cost, upgrade cost, sell refund, permission |
| Life loss | `sim.RegisterLifeHook` | `LifeLossContext`: `EnemyId`, `Amount`, `Cancelled` | Lives a leak costs |
| Status effects | `sim.RegisterStatusHook` | `StatusApplyContext`: definition, source, target, duration, `Cancelled` | Whether an effect attaches and for how long; also observes attach/refresh and removal with its `EffectRemoval` reason |
| Death and bounty | `sim.RegisterDeathHook` | `DeathContext`: `EntityId`, `Resolution`, `Bounty`, `Prevented` | Bounty paid for a kill, or preventing the death when health was restored above zero |

Each family has a matching `After…` observer: `AfterGoldChange`, `AfterSpawn`, `AfterTowerAction`, `AfterLifeLoss`, `AfterApplied` / `AfterRemoved`, `AfterDeath`. The existing `IDamageHook` (`sim.RegisterDamageHook`) is unchanged: raw damage before armor and resist, then an `AfterDamage` observer.

Cancelling a `Before…` hook has one defined consequence per family: an economy change returns `false` from `AddGold` / the command fails with `CommandFailure.Blocked`; a cancelled spawn still advances its wave schedule; a cancelled tower action fails with `CommandFailure.Blocked` (and the sell preview shows no refund); a cancelled life loss loses nothing; a cancelled status does not attach. The state hash records which hook families are faulted, so a run with a faulted hook cannot be compared with one without.

### Custom asset kinds

Seven ScriptableObject bases (`TDMaker.Unity.Authoring`, all with the same shape: a version field, a `Create…()` factory called once per bake, and a null return reported as a bake error) take their field in the maker editors, a **New** button that creates an asset in place, and `Custom ▸ <class>` for your subclasses:

| Asset kind | You implement | Field it goes into |
|---|---|---|
| `TargetSelectorAsset` | `ITargetSelector.Select(...)` | Entity asset **Target Selector** (`EntityAssetBase.targetSelector`) – per template, falling back to the world selector and then to the built-in scoring |
| `StatusEffectBehaviorAsset` | `IStatusEffectBehavior` (`OnAttached`, `OnRefreshed`, `OnTick`, `OnRemoved`) | Status effect **Behavior** (`StatusEffectAsset.behavior`), next to the effect's own damage, healing and shield |
| `ImpactActionAsset` | `IImpactAction.OnImpact(...)` | Impact payload **Custom Action** (`ImpactPayloadData.customAction`) – runs after the built-in payload operations, on the same hit |
| `CompletionRuleAsset` | `ILevelCompletionRule.IsComplete(...)` | Level **Rules > Completion Rule** (`LevelRulesData.completionRule`) |
| `MovementPolicyAsset` | `IMovementPolicy.TryGetWaypoint(...)` | Level **Rules > Movement Policy** (`LevelRulesData.movementPolicy`), friendly actors only |
| `PointRuleAsset` | `IPointRule.TryResolve(...)` | Spell **Point Rule > Custom Rule** and hero **Move Point Rule > Custom Rule** (`PointRuleData.custom`) |
| `UpgradeEffectAsset` | `IUpgradeEffect.ApplyTemplate` / `ApplySpell`, optional `Describe()` and `CollectUnits` | Upgrade shop effect kind **Custom** (`UpgradeEffectData.customEffect`) |

Two bases already existed and work the same way:

- `AbilityActionAsset` – **Custom Action** of any timed action (tower abilities, hero skills, enemy behaviors); the action runs with the other payloads of that action.
- `TemplateExtensionAsset` – the entity asset's **Extensions** list; it decorates the template at bake time, which is the only supported way to add custom data to a template (a module installs too late).

`Create > 2D Tower Defense Maker > Scripting` has one template per kind above plus `Simulation Module`, `Ability Action` and `Template Extension`.

### Code-level points

| Point | API | Use it for |
|---|---|---|
| Custom system | `ISimSystem`, `sim.RegisterSystem(system, SimStage, after)` | New per-tick rules |
| Custom component | `ICustomComponent`, `sim.RegisterComponent<T>(() => new T())`, `entity.CustomData.Get<T>()` | Mutable per-entity state (prewarmed, pooled, reset on reuse) |
| Custom command | `ICommand`, `ICommandHandler<T>`, `sim.RegisterCommandHandler` | New player inputs; `ICommandCodec` with type ids ≥ 1024 to keep them in recordings |
| Ability action | `IAbilityAction`, `AbilityActionDef`, `AbilityActionAsset` | Custom timed payloads |
| Damage hook | `IDamageHook`, `sim.RegisterDamageHook` | Damage caps, absorbs, reactions |
| Events out | `sim.PublishEvent(new SimEvent(kind, …))` with kinds ≥ `SimEventKind.CustomStart` | Tell the view, or your own listener, that something happened |
| Events in (Unity) | `SimulationRunner.EventRaised`, or the `TDGameEvents` component | Presentation, achievements, analytics ([Presentation](presentation.md#tdgameevents)) |
| State hash | `IStateHashContributor`, `sim.RegisterStateHashContributor` | Put your state into `ComputeStateHash()` |
| Opening lookups | `baked.TryGetAsset(...)`, `GetTower`, `GetHero`, `GetSpell`, `TryGetProjectile`, `TryGetEffect` | Read authoring data from an id |

Reserve command type ids from 1024 up, and custom `SimEventKind` values from `SimEventKind.CustomStart` up; both ranges are yours.

## Getting started

1. **Write the class.** Pick the kind under **Create > 2D Tower Defense Maker > Scripting > …** and rename it. The skeleton already overrides the right members, and a header comment states where the class belongs (an assembly outside the package, next to your game code).
2. **Create the asset.** Every field of one of these base types shows a **New** button with `Custom ▸ <YourClass>` and, at the bottom, `New script…`. Choosing your class creates `<Owner>_<Type>.asset` next to the owning asset, assigns it, and pings it in the Project window. The reference is undoable; the asset file is not (delete it by hand if you change your mind).
3. **Plug it in.** Modules go into the level's **Scripting > Modules** list or into the project set; the other kinds go into the field listed above; a command handler and codec go into your module and `SimulationRunner.CommandCodec`.
4. **See it run everywhere.** Press **Tools > 2D Tower Defense Maker > Dry Run Level** – the report header lists the installed modules and any fault – then **Play Level**, and finally the Unit Workshop sandbox and upgrade-shop preview, which install the same modules.

## Determinism rules

The simulation promises the same result for the same seed and inputs ([Determinism and Replay](determinism-and-replay.md)). Extensions are part of that promise:

- **Random numbers** come from `sim.Random` only – never `UnityEngine.Random`, `System.Random` or a time-based seed.
- **Time** is the fixed tick: `sim.Time`, `sim.State.Tick`, the `dt` a system receives. Never `Time.deltaTime`, `Time.time` or the wall clock.
- **Iteration order** is the stored order of the lists the simulation exposes (`sim.Entities.Enemies`, `Soldiers`, `Heroes`, effect bindings, the candidate buffer of a query). Never iterate a `Dictionary` or `HashSet` in a tick.
- **Per-entity state** lives in a custom component registered by your module, or in `EffectBinding.BehaviorState` for an effect behavior. Assets and template data are immutable configuration shared by every run.
- **Hash your state.** Systems, hooks, selectors, command handlers and custom components are picked up automatically when they implement `IStateHashContributor`; anything else is added with `sim.RegisterStateHashContributor`. A component's `AppendStateHash` runs once per `ComputeStateHash()`.
- **A fault changes the hash.** Every fault mixes its owner, stage and tick into `ComputeStateHash()`, so a run that lost an extension never matches a clean run – by design.
- **Version your module.** (id, `ModuleVersion`) is part of the run fingerprint and of the command log header. Keep `ModuleId` stable when you rename or move the type (override it) and raise `ModuleVersion` whenever the same data would install different logic; otherwise an old recording would replay silently against changed logic.

**Project Check warns about the common mistake**: a subclass of one of the bases that keeps a writable instance field Unity does not serialize and does not implement `IStateHashContributor` gets a **Scripting** warning (`… keeps runtime state in 'x' but does not implement IStateHashContributor: a stateful extension without a state hash can break replays`). Serialized configuration fields are not warned about, so keep configuration in serialized fields and runtime state in the component or the hash.

## Fault policy

An extension that throws never stops the game:

- The throw is caught at the seam (module `Install`, a system tick, a hook call, a command handler, a selector, an ability action, a behavior, an impact, a completion rule, a movement policy, a point rule, an upgrade effect), recorded once in `Simulation.Faults` as an `ExtensionFault` (owner, `ExtensionStage`, member, tick, exception), raised as `Simulation.ExtensionFaulted` and emitted as `SimEventKind.ExtensionFaulted`.
- **The whole owner is disabled for the rest of the run** – every system, hook, selector and handler that module registered. Other modules and all built-in code keep working. A throwing `Before…` hook loses its changes (the context is restored first).
- **Fallbacks are defined**: a faulted selector falls back to the world selector and then to the built-in scoring (a selector that returns `null` simply declines that attack), a faulted command handler rejects with `InvalidCommand`, a faulted ability action counts as "not executed", a faulted completion rule counts as satisfied, a faulted movement policy moves directly, a faulted point rule uses the built-in rule, and a faulted data extension type (behavior, impact, upgrade effect) is skipped for every entity.
- **Unity logs the exception once**, with the module asset (or owner) as the context. Event subscribers see one `ExtensionFaulted` per fault.

The built-in simulation code is not wrapped; a fault in your code is always local to your code.

## Debugging

- **Dry Run** (`Tools > 2D Tower Defense Maker > Dry Run Level`) is the fastest check. Its report header lists the installed modules (`Modules: <id> v<version>, …`, with ` (faulted)` on any that failed) and one `fault: <owner> | <stage>/<member> | tick <n> | <ExceptionType>: <message>` line per distinct fault across its three passes. A module that installs nothing or throws immediately shows up here before you ever press Play.
- **Find out whether the data is the cause.** Dry Run, the Unit Workshop sandbox and the upgrade-shop preview install modules; a scene component does not run in any of them. If the game behaves differently from Dry Run, check for logic that only a scene component installs.
- **Play Level** runs the real thing, scene components included; with **Replay On Start** set, the runner replays a recorded log tick for tick.
- **Compare hashes.** `sim.ComputeStateHash()` before and after a change, or between 1× and 3× speed, is the cheapest determinism test. A difference after a fault is expected (see above).
- **Replays check the setup.** `sim.CheckReplay(log)` returns `ReplayCheck` flags without touching the world, `TryStartReplay(log, out differences)` starts only a matching log, and `SimulationRunner` turns a refusal into one readable error and a `ReplayRejected(ReplayCheck)` event. A module list that differs from the recording shows as `ReplayCheck.Modules` ([Determinism and Replay](determinism-and-replay.md#replaying)).
- **Watch faults in a build.** `TDGameEvents` re-publishes `ExtensionFaulted` as a C# event and an `On Extension Faulted` UnityEvent (owner label and stage), so a fault appears in your own log or telemetry instead of only the editor console.
- **Keep the editor honest.** `Tools > 2D Tower Defense Maker > Validate Project` runs the **Scripting** category: a reference to a script that no longer compiles, a stateful extension without a hash, and a custom impact action on a payload that is disabled (it would never run).

## API stability

- The types, members and behaviors on this page are the supported surface of 1.x. Their signatures stay for the whole 1.x line; a needed change arrives as a new member or a new interface next to the old one, so updating the package does not break your assembly.
- **Asset data keeps opening**: your subclass fields are versioned through the framework's schema ([Versioning your own assets](extending.md#versioning-your-own-assets)), and the scripting assets are found by the same `Upgrade Asset Formats` pass as the maker's own.
- **Simulation rules are versioned separately.** `Simulation.CoreRulesVersion` (part of the replay rule fingerprint, `ReplayCheck.Rules`) changes when the core rules change. An update that changes rules therefore refuses older recordings instead of replaying them differently.
- Custom command type ids (≥ 1024) and custom `SimEventKind` values (≥ `CustomStart`) are yours; the package does not reuse them.
