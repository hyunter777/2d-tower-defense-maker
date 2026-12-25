# Changelog

## 1.4.0 (2026-12-24)

1.4.0 adds attacks that wait for their animation, pictures for each direction, and roads that join or lead through caves. All of it is
optional and needs no code. A project that uses none of the new settings plays as before, and its replays and saves keep working.

### Attack delay and bursts

- **Release Delay** on ranged attacks and **Strike Delay** on melee attacks: the attack animation starts first, and the shot or strike follows after the delay. The cooldown still counts from the attack start.
- **Extra Shots** and **Shot Interval**: one attack can fire several shots. Each shot deals the full damage and picks another target if the first one is lost.
- **Attack Release Frame** on art set entries shows the right attack frame at the moment of the shot. It also lets a tower that does not turn play its idle and attack frames.
- The **attack sound and attack VFX** of an attack with a delay play at each shot or strike. The new, optional **Wind Up Cue** plays at the attack start, for example a bow being drawn. It is the **Wind-up** row in the Workshop's Audio tab.
- The computed DPS counts bursts and delays, and **Project Check** warns when the last shot does not come before the cooldown ends, and when an enemy would stand still for too long while it shoots. See [Attack timing](authoring.md#attack-timing-delay-and-bursts).

### Directional art

- Towers, enemies, soldiers and heroes can show **side, back and front pictures**. Towers look at their target, units look where they walk. The side picture is mirrored for left and right.
- Three ways to set it up: **Up** and **Down** groups on art set entries, the Animator parameter **`Direction`** (turn on **Drive Animator Direction**, off by default), or three sprites on a prefab's `EntityView`. See [Directional art](presentation.md#directional-art).
- **Release Point** on art set entries: shots start at the bow or hand without a prefab. Prefabs can have a separate muzzle for the up and down views.
- **Unit Workshop**: the Attack preview plays the real timing with a timeline, and shows the pictures for each direction ([Attack timing and direction preview](editor-tools.md#attack-timing-and-direction-preview)).
- **Bulk frame registration** sorts files with `side`, `up` / `back` and `down` / `front` in their names into the right view. See [Bulk frame registration](editor-tools.md#bulk-frame-registration).

### Caves, doors and joined roads

- A path can **walk on to** another path or **lead through a tunnel** to it. Enemies in a tunnel are hidden for a set time and cannot be targeted or damaged. See [Caves, doors and joined roads](path-links.md).
- **Map Editor**: **When the path ends** links the selected path, **Split Path Here** puts a cave or door in the middle of a road, and links are drawn in the Scene view.
- **In the game**: enemies fade in and out at the ends of a tunnel. The Art Set has tunnel pictures, `Level View` has a **Draw Tunnels** switch for painted maps, and there are optional sounds and effects.
- **Project Check** finds missing targets, loops, wide gaps and very long tunnels.
- **Scripting**: `Entity.IsInTunnel`, `SimEventKind.TunnelEntered` and `TunnelExited`, `PathDef.WithFollowingTunnel`.

### Samples

- **Hollow Hill** (`Samples/HollowHill/HollowHillSample.unity`): a level with a cave through a hill and two roads that join behind it.
- **Longbow Post**: a long-range tower with side, back and front pictures that draws its bow before it shoots. See the [Sample gallery](samples.md#hollow-hill).

### Changes and fixes

- **Compatibility:** if your code already set an attack delay or several releases with `RangedAttackDef.WithCycle` or `MeleeDef.WithCycle`, the attack sound and attack VFX now play at each release instead of once at the attack start. For a sound at the start, use `Wind Up Cue`.
- The camera's **First Exit** focus and the intro pan follow linked paths to the final exit.
- Shots that start at a **Muzzle** no longer draw a short trail from the tower centre, and point the right way from their first frame.
- The **X and Y numbers** of positions and offsets are readable in narrow editor windows, such as the Map Editor beside the Scene view.
- **Content JSON** import: list entries from older files now get the normal default for fields the file does not contain.

### Documentation

- New chapter **Caves, doors and joined roads**, new sections **Attack timing** and **Directional art**, and new FAQ entries.

## 1.3.0 (2026-12-19)

1.3.0 adds turret towers and an endless mode. Both are data-only: turrets are set up on a view prefab, endless waves come
from a rules asset linked to a level. Levels, saves and replays made with 1.2 keep working, and a level without endless rules
keeps its content fingerprint and save stamp.

### Turret towers

- **Aiming weapons.** A tower view's `EntityView` has a new **Turret** group: **Aim Pivot** turns toward the tower's current target at **Aim Turn Speed** (degrees per second, default 540) with an **Aim Angle Offset** for the direction the art points, and **Aim Flip When Left** keeps side-view weapons upright. The simulation now keeps the aim target between shots (`Entity.AimTargetId`), so the weapon stays on its target during the cooldown. See [Turret towers](presentation.md#turret-towers).
- **Muzzle point.** With a **Muzzle** assigned, projectiles, launch effects and sounds, instant-hit and channel beams, chain origins and mechanic lines start at the barrel tip. Hits and timing are unchanged.
- **Recoil.** **Recoil Target**, **Recoil Distance** and **Recoil Return Time** push the barrel back when a shot is released and ease it back to rest.
- **Scene gizmos** for the pivot direction, the muzzle and the recoil, and prefab views can take their **build-menu icon** from the art set entry's `Icon`.
- **Unit Workshop turret preview**: a tower whose prefab has an aim pivot is previewed with its prefab sprites, a moving dummy target, turning, recoil, the muzzle flash and the flip ([Turret preview](editor-tools.md#turret-preview)).
- **New sample tower: Ballista**, a one-tier turret that fires slow, armor-piercing bolts, with its view prefab as a reference setup.

### Endless mode

- **Endless Rules** (**Create > 2D Tower Defense Maker > Endless Rules**, or **Create Endless Rules** in the Level inspector's new **Endless** group): after the authored waves, the level generates waves from an enemy pool (cost, first wave, weight) with a growing budget, health and bounty growth, boss waves every N generated waves, its own timing and an optional wave cap. See [Endless mode](endless.md).
- **Deterministic generation** from the simulation seed: the same seed and rules always give the same waves. Generated waves enter on every entry path in turn and hold at most 300 regular units plus bosses. The rules are part of the content fingerprint, so replays recorded with other rules are refused.
- **Win or survive.** Without a cap the level runs until defeat (and never earns stars); with a cap it is won after the last generated wave and rated as usual.
- **HUD**: `Wave 23` without a total for uncapped levels, a skull on generated boss waves, **Boss wave!** and **Enemies have +N% health** in the wave-call tooltip, and **Reached wave N**, **Best: wave M** and **New best!** on the result screen.
- **Best wave**: campaign saves keep it per level (profile format version 3, `CampaignProgress.GetBestWave` / `RecordBestWave`); outside a campaign the HUD keeps it in a local record file (**Record Local Best Wave** on `GameHud`). See [Best wave](endless.md#best-wave).
- **Scripting**: `Simulation.IsEndless`, `TotalWaves`, `HasNextWave` and `CurrentEndlessWave`; the HUD, `TDGameEvents` and the music player use them.
- **Editor**: the Wave Timeline previews the generated waves (**Endless** row; seed and number of waves), **Dry Run** follows endless levels and lists the generated waves, **Project Check** has an **Endless** category, and **Content JSON** exports and imports Endless Rules.
- **New sample: Crossroads Endless** (`Samples/Endless/EndlessSample.unity`): the Crossroads map with two opening waves, a six-enemy pool, a boss every fifth generated wave and the Ballista ([Sample gallery](samples.md#crossroads-endless)).

### Documentation

- New **Endless mode** chapter; new sections for turret towers (presentation), the Unit Workshop turret preview, the Wave Timeline endless preview, the Level inspector's Endless group, Dry Run and Project Check (editor tools), best wave saves (campaigns) and the new sample.

## 1.2.0 (2026-12-11)

1.2.0 is the update for your own logic: project data can now carry code, so a mechanic of yours runs in the game and in the editor's
test runs alike. Nothing you authored for 1.0 or 1.1 has to change – old assets, saves and replays keep working.

### Scripting

- **Simulation modules.** A `SimulationModuleAsset` attaches systems, hooks, per-entity state, target selectors and command handlers to a level, either in the level's own **Modules** list or in a project-wide set (`Assets/Resources/TDMakerModules.asset`, **Create > 2D Tower Defense Maker > Simulation Module Set (Project Default)**). The runner, **Dry Run**, the Unit Workshop sandbox and the upgrade-shop preview all install the same list, so what you test is what ships. The old scene wiring (`SimulationRunner.SimulationStarted`, `AddTemplateDecorator`) still works and is still the way to touch templates and views.
- **Six hook families** in the core: economy (`IEconomyHook`), spawns (`ISpawnHook`), build / upgrade / sell (`ITowerHook`), life loss (`ILifeHook`), status effects (`IStatusHook`) and death (`IDeathHook`). A `Before…` callback may adjust values or cancel the operation; a matching `After…` callback observes the result. Hooks run in registration order, allocate nothing and are part of the state hash.
- **Seven new custom asset kinds**, each with a field in the maker editors: per-template target selectors, status-effect behaviors, impact actions, completion rules, movement policies, point rules and permanent-upgrade effects. `AbilityActionAsset` and `TemplateExtensionAsset` work as before.
- **Create > 2D Tower Defense Maker > Scripting** writes a compiling skeleton for each of the ten kinds, and every scripting field grows a **New** button: `Custom ▸ your class` creates the asset next to the one you are editing, `New script…` writes another skeleton.
- **A broken extension cannot break the game.** An extension that throws is reported once and disabled for the rest of the run, with a defined fallback for each point, while the game continues. Dry Run lists the installed modules and every fault; **Project Check** has a **Scripting** category for missing scripts, stateful extensions without a hash and a custom impact action on a disabled payload.
- **Determinism is built in**: modules have an id and a version that join the run fingerprint, so a replay made with another module list is refused instead of diverging, and the state hash covers custom state through `IStateHashContributor`.
- **New guides:** [Scripting](scripting.md) (extension map, determinism rules, fault policy, debugging, API promise) and [Scripting recipes](recipes.md) (eight worked examples).

### Sample recipes

- `Samples/Extending` now ships eight recipes, one extension point each: lowest-health targeting, a bounty bonus, a boss phase, a spreading burn, per-wave scaling, a survive-time victory, a no-sell zone and a custom player command with its replay codec. Each is a commented class plus a ready-made asset, and the folder also has `ExtendingModule`, the data form of the old scene example. The sample generator writes them, including `RecipesLevel`, a copy of the Basic level with the recipes switched on for **Dry Run** and **Play Level**.

### Editor tools

- **Spell Editor** (**Tools > 2D Tower Defense Maker > Spell Editor**): a list, a grouped form and a preview column for spells – cast rules, point rule (including custom rules), strikes and their impact payload, lingering areas, cast VFX and audio, plus a status line that runs the Validator's spell checks and a trial bake.
- **Content JSON**: **Content > Export Selected to JSON…** writes maker assets (with their references) to a readable, deterministic file, and **Content > Import JSON…** plans the import first – matching assets by guid or path, showing every field change, every unresolved reference and every warning – and only then applies it, in one undo step. Unknown asset types, newer files and newer schema versions are refused with the reason.
- **Upgrade Tree**: the side panel no longer develops a horizontal scrollbar when the window is narrow.
- **Unit Workshop**: the preview's action buttons and its Play / Pause, Restart and Grid controls use the maker theme, so the selected action is visible in both editor skins.
- **New Save menus**: **Open Save Folder** and **Clear Play Level Saves** ([Saves](#saves)).

### Saves

- Every save now records a **stamp**: the campaign, a content hash of its levels and shop (plus the project's modules) and the campaign's **Save Compatibility** value. A save whose content changed still opens, says **Content changed since this save** and is restamped; a save of another campaign or of an older compatibility level is shown as **Not compatible with this version of the game**, cannot be played and is never overwritten. Raise **Save Compatibility** on the Campaign asset when an update changes what saved values mean.
- A save written by a **newer** version is left in place (a copy is kept as `.newer`), shown as **Saved by a newer version**, and can only be deleted. Unreadable saves are moved aside as `.bad` (`.bad2`, …) instead of `.bak`; files earlier versions wrote are still listed.
- **Editor saves get their own folder per project** (`persistentDataPath/TDMakerEditor/<product>-<project hash>/`), and **Play Level** keeps its saves in `PlayLevel/` below it, so a test play never mixes with campaign progress. Existing editor saves are copied over once, and **Tools > 2D Tower Defense Maker > Open Save Folder** opens the place where they are.

### Replay

- The command log format 3 stores four fingerprints – permanent upgrades, simulation modules, content and rules – next to the seed. `CheckReplay` reports what differs without starting anything, `TryStartReplay` starts a matching log and otherwise returns the differences, and `SimulationRunner` turns a refusal into one readable error plus a `ReplayRejected` event instead of an exception. An unreadable replay file is renamed `.bad` and the level starts normally. Older logs still replay: a fingerprint of 0 means "unknown" and is skipped.

### Presentation

- **TD Game Events** (**Add Component > 2D Tower Defense Maker > TD Game Events**) re-publishes gameplay as friendly events – enemy killed and leaked, gold and lives changed, wave started, tower built / upgraded / sold, hero level, spell cast, victory, defeat and an extension fault – as C# events with payload structs and as UnityEvents for the Inspector. It only reads the simulation.
- The sample characters are **animated**: idle, walk, attack and death frame loops for all 16 sample units (451 frames), replacing the single walking sprite.
- **Animated effects**: an art set can now play a build animation when a tower is built, upgraded or sold (**Build Frames**; empty keeps the old flash). The samples use new animated pixel-art impacts (the existing **Impact Frames** of an art set entry) for cannon, mortar, arcane, storm, void and shield-bash hits, and a dust puff for building and selling.
- **Melee hit effects**: melee hits between units now play a hit animation on the target, chosen by the attacker's art set entry (**Melee Hit Frames**, size and frame rate; empty keeps the old behaviour), and units without hurt frames flinch briefly when hit. The samples use a gold slash for blades and a dusty thump for blunt weapons.
- **New sample sounds**: the 32 sample effects and 5 music tracks were replaced with CC0 recordings (file names and GUIDs unchanged, credits in `ThirdPartyNotices.txt`).

### Documentation

- New **Scripting** and **Scripting recipes** chapters; updated authoring reference (target selector, behavior, custom action, completion rule, movement policy, custom point rule, custom upgrade effect, simulation modules), editor tools (Spell Editor, Content JSON, scripting menus, Project Check, save menus), campaigns (save stamp and compatibility, save folders, Play Level saves), determinism and replay (log format 3, fingerprints, replay checks) and presentation (TD Game Events, animated samples).

## 1.1.0 (2026-11-21)

1.1.0 is an update to the editor experience. It does not change simulation rules or the runtime API, so projects made with 1.0.0 keep working.

### Project Overview hub

- **Tools > 2D Tower Defense Maker > Project Overview** is the new hub, with a page strip for **Overview**, **Content**, **Project Check** and **Samples**. The Overview page shows one card per content kind (levels, wave sets, towers, enemies, soldiers, heroes, spells, projectiles, status effects, campaigns and upgrade shops) with the number in your project, and shortcuts to every editor, the manual and the API reference.
- The new **Content** page lists every maker asset with a kind filter and counts, a search by name or folder, an **Issues only** filter, and details with the asset's project-check problems, what uses it and what it uses; **Open**, **Select in Project** and (for levels) **▶ Play Level** act on the selected asset.
- **Tools > 2D Tower Defense Maker > Validate Project** opens the hub on **Project Check** and starts a scan; **Samples > Browse Samples** opens it on **Samples**. **Run check** re-runs the scan from the page, with **Errors** / **Warnings** / **Notes** toggles and their counts, a search over messages and categories, a severity tag on every row and keyboard navigation (↑/↓/Enter; a quick double click opens the owning editor).
- The **Samples** page lists one block per sample scene with **Open** and **Not installed** states, refreshed on focus. Sample regeneration stays in the customer **Samples** menu and the page runs it for you.
- It opens by itself the first time a project loads 2D Tower Defense Maker, and at each editor start while **Show on startup** is on (stored per project). It never opens in batch mode. Click a content card (or **Browse all content**) to open the **Content** page on that kind.
- The 1.0 **Welcome** window became this hub. The startup preference carries over, and code that calls `WelcomeWindow.Open()` still opens the hub (the type is marked obsolete).

### Editor look and docking

- The hub, the five maker editors (Map Editor, Unit Workshop, Wave Timeline, Upgrade Tree, Upgrade Shop) and the Validator share a new UI Toolkit layout with themed headings, buttons, cards and lists. The New Level wizard, the new-asset dialog, the custom inspectors and the Unit Workshop's tab pages use the same frame in 1.1.0, with the same fields and the same behaviour.
- Editor text uses the Geist typeface, loaded for editor windows only (SIL Open Font License 1.1, see `ThirdPartyNotices.txt`).
- The hub and the maker editors share one window: the first maker window you open floats, and every later maker window opens as a tab in it - normally beside the Project Overview, which opens on the first load. The New Level wizard remains a standalone dialog, and the full Validator list can still open as its own window next to the Map Editor (**Open list**).

### Menus

- The customer menu is grouped into Start, Editors, Check and play, Samples and Help bands separated by lines, in that order.
- Maker-development tools (**Capture Sample Screenshot**, **Reimport Sample Art**) moved to **Tools > 2D Tower Defense Maker (Dev)**. They are used when producing the sample content and the store screenshots, not when building a game.
- The **Welcome** entry is gone; use **Project Overview**. All other editor menu paths are unchanged.

### Play Level

- **▶ Play Level** starts a level from the Map Editor, the Wave Timeline, the Level inspector, the New Level wizard or the Project window's right-click menu: it saves the level, opens the scene that plays it (or builds a temporary scene from the level asset when no scene does), enters Play mode, and reopens the scenes that were open before when Play mode stops.

### Data formats

- Every maker asset now records the data format it was saved with. Assets saved by an older release still open (the migration runs in memory) and appear in the Validator's new **Data format** rule as warnings; assets saved by a newer package are errors and are never modified.
- **Tools > 2D Tower Defense Maker > Upgrade Asset Formats** re-saves outdated assets in the current format. It asks for confirmation and is not undoable, so commit or back up first; the Project Overview's **Project Check** summary shows the same notice with an **Upgrade…** button, and `TDMaker.Editor.AssetFormatUpgrade.RunBatch` does it headlessly for `-executeMethod`.
- `IVersionedAsset` and `AssetSchema.RegisterStep` let your own `ScriptableObject` assets - and subclasses of the maker's asset bases, through `ISubclassVersionedAsset` - carry their own version and migration steps. Steps must be idempotent and must not call Unity API; see [Extending the Framework](extending.md#versioning-your-own-assets).

### Documentation

- The manual covers the new hub pages, the Content browser, Play Level and data formats, and its editor screenshots were recaptured for the UI Toolkit windows. The API reference was regenerated from this release and still lists `WelcomeWindow` as obsolete.

## 1.0.0

The first version of **2D Tower Defense Maker** includes:

- A fixed-tick, engine-independent C# simulation with command recording, replay and state hashes.
- Multi-lane paths, waves, branching towers, purchased abilities, blocking barracks, controllable heroes and player spells.
- Damage, armor and resistance rules; status effects; chains, pulses, shields, traps, mine fields, beams, companions and on-site revival.
- The New Level wizard, Map Editor, Unit Workshop, Wave Timeline, Upgrade Tree, Project Validator and headless Dry Run.
- Campaign progression, best-star ratings, three save slots, a world map and permanent star-upgrade tracks.
- Pooled Unity views, a TextMesh Pro/uGUI HUD, VFX and audio hooks, music transitions and camera framing.
- Twin Roads, Crossroads and Winding Pass, plus a complete title-to-campaign sample flow and compiled extension examples.

### Sample presentation and onboarding

- Inter 4.1 Regular, Medium, SemiBold and Bold faces with static SDF atlases, explicit sample-theme assignments and bundled OFL notices. The optional dynamic Noto Sans KR fallback remains included.
- Separate padded title and price regions on buttons and upgrade cards, larger sample small/body text and no sample text shadow.
- English and Korean interface/content tables and live relabeling APIs. The sample title starts in English without language-selection buttons.
- A consistent **Start Wave** label, more generous starting resources and gentler pacing across the three sample levels.
- New Unit Workshop assets are selected and scrolled into view after clearing list filters. Map Editor results stay visible above its scrolling content.
- Fresh levels include an optional starter reinforcement spell; sample audio remains an explicit opt-in.
- Maker runtime/tools are independent of optional sample content. Fresh starter assets are created in the user's own game folder.
- Low hero cards show portraits, names, levels, health and experience bars, with a selected-card border. Skill-purchase controls remain an explicit option for projects using manual progression.
- Updated English guides and actual authoring screenshots cover Welcome, New Level, Unit Workshop and the Map Editor. AI-assisted development and sample audio generation are disclosed in the notices.

See [Quick Start](quick-start.md) for the first level, [Presentation](presentation.md) for typography and localization, and [Support and licenses](support-license.md) for notices.
