# Scripting recipes

Eight small, complete extensions, one per extension point. Each one is ordinary C# in the optional Samples add-on, in `Assets/TDMaker/Samples/Extending/Scripts/Recipes/` (assembly `TDMaker.Samples.Extending`); copy the file into your own project, change the numbers, keep the shape. [Scripting](scripting.md) explains the points themselves; this page is what they look like in practice.

| Recipe | Class (asset kind) | Extension point | Where to plug it in |
|---|---|---|---|
| [Lowest health target](#lowest-health-target) | `LowestHealthTargetSelector` (`TargetSelectorAsset`) | `ITargetSelector` | A tower or unit asset's **Target Selector** |
| [Bounty bonus](#bounty-bonus) | `BountyBonusModule` (`SimulationModuleAsset`) | `IEconomyHook` | Level **Modules**, or the project module set |
| [Boss phase](#boss-phase) | `BossPhaseModule` (`SimulationModuleAsset`) | Custom system + custom component | Level **Modules** |
| [Spreading burn](#spreading-burn) | `SpreadingBurnBehavior` (`StatusEffectBehaviorAsset`) | `IStatusEffectBehavior` | A status effect asset's **Behavior** |
| [Wave scaling](#wave-scaling) | `WaveScalingModule` (`SimulationModuleAsset`) | `ISpawnHook` + `IDamageHook` | Level **Modules** |
| [Survive time](#survive-time) | `SurviveTimeCompletionRule` (`CompletionRuleAsset`) | `ILevelCompletionRule` | Level **Rules > Completion Rule** |
| [No-sell zone](#no-sell-zone) | `NoSellZoneModule` (`SimulationModuleAsset`) | `ITowerHook` | Level **Modules** |
| [Custom command](#custom-command) | `CustomCommandModule` (`SimulationModuleAsset`), `CustomCommandButton` | `ICommandHandler<T>` + `ICommandCodec` | Level **Modules**, plus the runner's codec |

Each recipe also has a Create menu entry – **Create > 2D Tower Defense Maker > Samples > Recipes > …** – so you can make your own copy of any asset it needs. The sample's content generator can build the whole set at once: `TDMaker.Editor.SampleContentGenerator.GenerateExtendingSamples` writes one asset per recipe into `Samples/Extending/Data`, plus the spreading-burn effect, an archer armed with `LowestHealthTarget`, and `RecipesLevel.asset` – a copy of the Basic level with the recipes switched on, made for **Dry Run** and **Play Level**.

Two ways are shown side by side in the same sample folder: these recipes as **modules** (the preferred form) and `ExtendingSample`, the original scene component. `ExtendingModule` is the module form of that scene example. Use one or the other, not both: the second one registers the same component types and fails to install.

## Lowest health target

**What it does.** Every shot goes to the in-range enemy with the lowest current health, so a tower works a pack down from the most damaged unit instead of the built-in order. An optional threshold only considers enemies already weakened to a share of their maximum.

**Where to plug it in.** A tower, enemy, soldier or hero asset's **Target Selector** field. The field belongs to one template, so a tower that upgrades into a different template takes that template's selector; assign the same asset to every tier when the behavior must survive an upgrade.

```csharp
public Entity Select(Simulation simulation, in TargetQuery query, SpatialQueryBuffer candidates)
{
    Entity best = null;
    float bestHealth = float.MaxValue;
    for (int i = 0; i < candidates.Count; i++)
    {
        Entity target = candidates[i];
        if (target.Health == null || !simulation.IsEligibleTarget(target, query)) continue;
        if (maximumShare > 0 && target.Health.Maximum > 0 && target.Health.Current > target.Health.Maximum * maximumShare) continue;
        float health = target.Health.Current;
        if (best == null || health < bestHealth || (health == bestHealth && target.Id < best.Id))
        {
            best = target;
            bestHealth = health;
        }
    }
    return best;    // null declines the attack for this cycle instead of throwing
}
```

**Notes.** An equal-health tie keeps the lower entity id, so the pick never depends on the order of the spatial index; the selector is immutable and rolls no random numbers, so it needs no state hash. A `null` result declines that attack instead of throwing. In `RecipesLevel` only the first archer tier carries the selector, so upgrading that tower falls back to the world selector – an intentional demonstration.

## Bounty bonus

**What it does.** Adds a percentage to kill bounties. Leak bounties, refunds and spends are untouched.

**Where to plug it in.** A level's **Modules** list, or the project module set (`Assets/Resources/TDMakerModules.asset`) to change every level's economy.

```csharp
public void BeforeGoldChange(Simulation simulation, ref GoldChangeContext change)
{
    if (change.Reason != GoldReason.Bounty || change.Amount <= 0 || percent <= 0) return;
    change.Amount += change.Amount * percent / 100;
}
```

**Notes.** Integer arithmetic on a value the tick already computed: no random roll, no per-entity state, so the state hash is unchanged. `GoldReason.Bounty` is only the kill payment – `LeakBounty`, `SellRefund`, `EarlyCall`, `Build`, `Upgrade` and `AbilityPurchase` all pass through the same hook and are deliberately ignored. A cancelled or faulted economy hook fails the command with `CommandFailure.Blocked` rather than paying something else.

## Boss phase

**What it does.** Watches one enemy template and, the first time an enemy of that template drops to or below a health share, attaches a permanent "enraged" status effect (faster, harder hitting) and publishes `PhaseChanged`. Once per enemy.

**Where to plug it in.** A level's **Modules** list; set **Template Id** to the enemy to promote.

```csharp
public override void Install(Simulation simulation)
{
    if (string.IsNullOrEmpty(templateId)) return;
    simulation.RegisterComponent(() => new BossPhaseState());
    simulation.RegisterSystem(new BossPhaseSystem(templateId, healthShare, PhaseEffect()), SimStage.Effects, after: false);
}

private sealed class BossPhaseState : ICustomComponent, IStateHashContributor
{
    public byte Phase;
    public void Reset(EntityTemplate template) { Phase = 0; }
    public void AppendStateHash(ref StateHasher hash) => hash.Add(Phase);
}
```

**Notes.** The system runs before the effects stage so the new modifiers apply in the tick they are added, scans the enemy list in its fixed order and reads health only; the phase flag is a custom component, hashed through `IStateHashContributor`. The buff is a status effect, not a template swap, because a template is baked before the run and the core has no public template replacement – a status effect is the supported way to change the speed and output of a living enemy. Its `effectDuration` defaults to 100000 seconds, i.e. "until the run ends". The custom event is `PhaseChanged = SimEventKind.CustomStart + 30`, so a view can react with pooled VFX or a sound.

## Spreading burn

**What it does.** A burning enemy may pass the same effect to one nearby enemy. Each binding spreads a limited number of times and every jump raises the chain's generation, which stops at a maximum – so a chain gets shorter as it travels.

**Where to plug it in.** A status effect asset's **Behavior** field, on top of that effect's own periodic damage.

```csharp
int generation = (int)(self.BehaviorState >> 32);
int spreads = (int)(self.BehaviorState & SpreadMask);
if (generation >= maxGenerations || spreads >= spreadsPerBinding) return;
if (simulation.Random.NextFloat() >= chance) return;    // the roll always happens, so the stream stays stable
```

**Notes.** Exactly one roll per live binding per tick, from `simulation.Random` (never `UnityEngine.Random`), and candidates are scanned in ascending id order, so replays spread identically. The counters live in `EffectBinding.BehaviorState` (low 32 bits: spreads this binding made, high 32 bits: its generation), which the core already hashes with the binding – the recipe therefore needs no custom component. Enemies that already carry the same effect are skipped, so one enemy never stacks the chain on itself; the query buffer is allocated once per behavior instance and reused. Publishes `BurnSpread = SimEventKind.CustomStart + 31` (victim id, source id) and is shown on the sample effect `Effect_SpreadingBurn`, a copy of a venom effect with this behavior attached.

## Wave scaling

**What it does.** From a chosen wave on, every enemy takes less damage – by exactly the factor that makes it worth `+K%` effective health per wave.

**Where to plug it in.** A level's **Modules** list. Only wave spawns are scaled: a summon has a wave number of zero.

```csharp
public void AfterSpawn(Simulation simulation, in SpawnResult result)
{
    if (result.Entity == null || percentPerWave <= 0) return;
    int wave = result.Request.WaveNumber;
    if (wave < firstWave) return;
    WaveScalingState state = result.Entity.CustomData.Get<WaveScalingState>();
    if (state == null) return;
    state.DamageScale = 1f / (1f + (wave - 1) * percentPerWave / 100f);
}

public void BeforeDamage(Simulation simulation, ref DamageContext hit)
{
    Entity target = simulation.Entities.Get(hit.TargetId);
    WaveScalingState state = target?.CustomData.Get<WaveScalingState>();
    if (state == null || state.DamageScale >= 1f) return;
    hit.Amount *= state.DamageScale;
}
```

**Notes.** A documented compromise: a template is immutable after the bake and an entity's maximum health cannot be raised after spawn, so the recipe scales the *effect* of health instead of the number. Time-to-kill matches a real `+K%` health, and every damage channel (poison and true damage included) is scaled the same way, because the factor sits in the damage hook, before armor. The per-entity factor is a hashed custom component; the multiplier always counts from wave one, so starting later jumps straight to that step. If you truly need a different template per wave, decorate the templates at bake time instead – a module installs after the bake.

## Survive time

**What it does.** Victory still needs every wave cleared *and* the clock to pass a threshold, so a level can outlast its last wave.

**Where to plug it in.** The level's **Rules > Completion Rule**. Leave it empty for the normal "clear every wave" victory.

```csharp
public bool IsComplete(Simulation simulation) => simulation.Time >= seconds;
```

**Notes.** Only the fixed step count is compared, never a wall clock, and the rule keeps no state, so a replay wins on the same tick. The threshold counts from the start of the level, not from the end of the last wave, and a level with no waves wins as soon as the clock passes it. A rule that throws counts as satisfied for that check and is disabled for the rest of the run.

## No-sell zone

**What it does.** Refuses the sell command on the listed build slots. The player keeps tower, gold and seat, and the command is rejected with `CommandFailure.Blocked`.

**Where to plug it in.** A level's **Modules** list; fill **Slots** with build slot indices – the same index the level uses for its build slots and `Simulation.GetTowerAtSlot`.

```csharp
public void BeforeTowerAction(Simulation simulation, ref TowerActionContext action)
{
    if (action.Action != TowerAction.Sell) return;
    for (int i = 0; i < slots.Length; i++)
        if (slots[i] == action.Slot) { action.Cancelled = true; return; }
}
```

**Notes.** The sell preview runs the same hook, so a protected seat also shows no refund before the player commits; build and upgrade are untouched, so a level never costs more to finish. No random numbers, no per-entity state. The default slot list (`3, 4`) is an arbitrary pick from the Basic map, not a balance decision.

## Custom command

**What it does.** A player command that spends gold to heal every living soldier and hero by a share of its maximum health. It is the shape every custom command has: an immutable command class, a handler that returns a `CommandFailure`, and a codec so recorded runs stay replayable.

**Where to plug it in.** The handler comes from the level's **Modules** list; the codec goes into `SimulationRunner.CommandCodec`. `CustomCommandButton` (a scene component, **Add Component > 2D Tower Defense Maker > Samples > Emergency Repair Button**) installs the codec when no other one is set and calls `runner.Enqueue(new EmergencyRepair())` from its `Repair()` method – wire that to a `Button.onClick`, a key or a tutorial.

```csharp
public CommandFailure Handle(Simulation simulation, EmergencyRepair command)
{
    if (simulation.State.Phase != GamePhase.Running) return CommandFailure.GameEnded;
    if (!AnyWounded(simulation)) return CommandFailure.InvalidEntity;      // nothing to heal: keep the gold
    if (simulation.State.Gold < cost) return CommandFailure.InsufficientGold;
    if (!simulation.AddGold(-cost, 0)) return CommandFailure.Blocked;      // an economy hook refused the spend
    int healed = Heal(simulation);
    simulation.PublishEvent(new SimEvent(Repaired, value: healed, intValue: cost));
    return CommandFailure.None;
}
```

**Notes.** Gold is paid before anything is healed, so a refused spend never heals for free, and a run with nothing to repair is rejected (`InvalidEntity`) without charging. The handler walks the soldier and hero lists in their stored order and heals a constant share, so replays match; the command carries no state of its own but is hashed, and `Repaired = SimEventKind.CustomStart + 32` reports how many units were healed and what was paid. The codec's type id is 1101, above the 1024 reserved for applications – and **one codec serves a runner**, so a game with several custom command types needs one codec that knows all of them (the Extending sample's stance command uses 1024).

## More in the same folder

The rest of `Samples/Extending` is not a recipe list but one mechanic built end to end: `Barrier` / `BarrierState` / `BarrierData` (template data plus a runtime component through a `TemplateExtensionAsset`), `BarrierDamageHook`, `LowestBarrierSelector`, `RechargeBarrier` (with its `AbilityActionAsset`), `Stance` (command, handler, codec) and `HazardZoneSystem` (a custom system with a custom event). `ExtendingSample` wires them from a scene component; `ExtendingModule` installs the same set as data so Dry Run and Play Level see it. The barrier is the one part a module cannot reproduce – writing barrier data onto a template happens at bake time, which is the scene decorator's job (or an asset's **Extensions** list, which the module variant expects).
