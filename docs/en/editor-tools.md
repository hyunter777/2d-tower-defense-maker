# Editor Tools

| Tool | Where |
|---|---|
| Project Overview | **Tools > 2D Tower Defense Maker > Project Overview** (the hub; opens by itself the first time a project loads 2D Tower Defense Maker) |
| New Level wizard | **Tools > 2D Tower Defense Maker > New Level** |
| Map Editor | **Tools > 2D Tower Defense Maker > Map Editor** (or **Open Map Editor** on Level / Path Authoring) |
| Unit Workshop | **Tools > 2D Tower Defense Maker > Unit Workshop** (or **Open in Unit Workshop** on an Enemy) |
| Path and lane editor | Select a GameObject with **Path Authoring** |
| Build slot handles | Select a GameObject with **Build Slot Authoring** |
| Wave Timeline | **Tools > 2D Tower Defense Maker > Wave Timeline** |
| Upgrade Tree | **Tools > 2D Tower Defense Maker > Upgrade Tree** |
| Upgrade Shop | **Tools > 2D Tower Defense Maker > Upgrade Shop** |
| Spell Editor | **Tools > 2D Tower Defense Maker > Spell Editor** |
| Content JSON | **Tools > 2D Tower Defense Maker > Content > Export Selected to JSON…** / **Import JSON…** |
| Project Validator | **Tools > 2D Tower Defense Maker > Validate Project** (opens the hub's **Project Check** page) |
| Dry Run | **Tools > 2D Tower Defense Maker > Dry Run Level** |
| Upgrade Asset Formats | **Tools > 2D Tower Defense Maker > Upgrade Asset Formats** |
| Save folders | **Tools > 2D Tower Defense Maker > Open Save Folder** / **Clear Play Level Saves** |
| Sample browser | **Tools > 2D Tower Defense Maker > Samples > Browse Samples** (opens the hub's **Samples** page) |
| Sample generator | **Tools > 2D Tower Defense Maker > Samples > Regenerate Sample Content** |
| TMP Essential Resources | **Tools > 2D Tower Defense Maker > Import TMP Essential Resources** |
| This manual | **Tools > 2D Tower Defense Maker > Online Documentation** |

Maker-development tools (sample screenshots and sample art reimport, installed with the optional Samples add-on) live under **Tools > 2D Tower Defense Maker (Dev)**. They are not needed to build a game.

All range ellipses drawn by the tools use the same shape as the simulation (`RangeShape`). The Y scale is taken from the open scene (level override, else the runner's value, else 0.8).

---

## Project Overview

**Tools > 2D Tower Defense Maker > Project Overview** is the hub. It opens by itself the first time a project loads 2D Tower Defense Maker, and then at each editor start while **Show on startup** is on (stored per project). It never opens in batch mode. A page strip switches between **Overview**, **Content**, **Project Check** and **Samples**.

- **TextMesh Pro row** (Overview) – *TextMesh Pro is ready.* or an **Import** button that imports the Essential Resources.
- **START** (Overview) – **New Level…**, **Map Editor**, **Unit Workshop**, **Wave Timeline**, **Upgrade Tree** and **Upgrade Shop** open the editors. **New Level** defaults to fresh assets in your own folder and works without the Samples add-on.
- **CONTENT** (Overview) – one card per content kind with its count in the project: Levels, Wave Sets, Towers, Enemies, Soldiers, Heroes, Spells, Projectiles, Status Effects, Campaigns and Upgrade Shops. Click a card to open the **Content** page on that kind; **Browse all content** opens it on every kind.
- **PROJECT CHECK** page – the Validator itself: **Run check** (F5), **Errors** / **Warnings** / **Notes** toggles with their counts, a search over messages and categories, and a severity tag on every row. The Overview page shows the latest counts with **Run check** and **Show problems**, plus a **Data format** notice with an **Upgrade…** button when assets were saved by another package version ([see below](#upgrading-assets-after-a-package-update)). The **Validate Project** menu opens this page and runs a scan straight away.
- **SAMPLES** page – one block per sample scene with **Open** and **Not installed** (missing samples are not a setup failure). The **Samples > Browse Samples** menu opens this page.
- **Help row** (Overview) – **Browse Samples** (shows the Samples page), **Online Manual**, **API Reference** and **Show on startup**.

The hub and the maker editors share one floating window: whichever maker window you open first becomes that window, and every later maker window (Map Editor, Unit Workshop, Wave Timeline, Upgrade Tree, Upgrade Shop) opens as a tab in it. The Project Overview opens on the first load, so in normal use the editors appear as tabs beside it. The **New Level** wizard stays a standalone dialog, and the complete Validator list opens separately from the Map Editor's **Open list**, next to the Map Editor (see [Project Validator](#project-validator)). The 1.0 **Welcome** window became this hub in 1.1: existing calls to `WelcomeWindow.Open()` (obsolete) still open the Project Overview, and the startup preference carries over.

### Content page

**Content** lists every maker asset in one place. The kind dropdown filters by kind and shows each kind's count, the search field matches asset names and folder paths, and **Issues only** keeps the assets with errors or warnings from the last project check. **Refresh** scans the project again.

- The coloured dot on a row is the worst problem from the last check: accent when there is none (or only notes), orange for a warning, red for an error.
- The details show the asset's preview, name, kind and path, then **PROBLEMS** (from the last project check; run the check first), **USED BY** (maker assets that reference it) and **USES** (maker assets it references). Click a referenced asset to show it on this page.
- **Open** opens the asset in its editor and **Select in Project** highlights its file. Levels and Campaigns have no dedicated editor, so **Open** only selects them for the Inspector. Levels also get **▶ Play Level** ([see below](#play-level)).
- **↑/↓** move the selection, **Enter** or a double click opens it. Lists stop at 300 rows; narrow the search to see more.

![Content page with a tower selected: asset list, sprite preview, problems and the levels and shops that use it](assets/images/content.png)

### Samples page

**Tools > 2D Tower Defense Maker > Samples > Browse Samples** opens the hub on its **Samples** page, which separates the complete **Sample Game** (title, slots, campaign, star shop and battles) from feature examples (Basic, Crossroads, Winding Pass, Crossroads Endless and Hollow Hill). It also links back to New Level. Sample regeneration stays in the same **Samples** menu and the page runs it for you; it is available only when the add-on's editor scripts are installed and asks before resetting generated samples. These examples demonstrate choices you can replace in your own game; they are not mandatory Maker configuration.

---

## New Level wizard

**Tools > 2D Tower Defense Maker > New Level** makes a playable level in one step.

Use **Online Quick Start** in the wizard to open the first-level walkthrough in your browser.

| Input | Meaning |
|---|---|
| Level Name | Scene and asset names; fresh assets get template ids starting with the name (`mylevel_walker`, a number is added when the name is taken). |
| Folder | Default `Assets/TDMakerContent/<Name>`. Folders inside `Assets/TDMaker` (the package and its samples) are refused. |
| Background | Optional painted map (Sprite, or a Texture that is re-imported as a Sprite). The default path and slots are stretched to the map, it becomes the Level View ground art and the camera is clamped to it. |
| Starter content | **Sample kit**: the Basic sample's archer, barracks, cannon and arcane towers, its enemies, the Warden and two spells (the level refers to `Samples/Basic`). **Fresh starter assets**: new assets in `<Folder>/Data` from the Unit Workshop presets – Walker (standard enemy), Archer Tower with Archer Tower II, Barracks with Footman, and Captain (melee hero) when **Include Hero** is on. |
| Include Starter Spell | Adds a reinforcement spell to fresh starter content; enabled by default. Its soldier asset is created in the same Data folder. |
| Waves | 1–30 (default 3). Each wave is larger than the last; the waves together always send more enemies than the level has lives, so an undefended level is lost. |
| Use Sample Sounds | Fills the units' sound cues, the level music and the scene's interface sounds with the sample audio (`Samples/Audio`). Disabled by default; enable it when the sample audio is available and you want to use it. Off: every cue and track stays empty, so a level made from fresh starter assets does not depend on the Samples folder (assign your own clips later). |

It creates `<Folder>/<Name>.unity` and `<Folder>/Data/` (`<Name>_Level`, `<Name>_Waves`, `<Name>_HudTheme`, `<Name>_SpriteUnlit` and the fresh units). The scene is built by the same code as the sample scenes: camera, **Level Authoring** with one **Path Authoring** (two lanes, entrance at the left edge, exit at the right edge) and six **Build Slot Authorings** ordered from the entrance with rally points on the nearest road, and the `2D Tower Defense Maker` object (Simulation Runner, Entity View Registry, Level View, VFX Pool, Audio Cue Player, Music Player, Game Settings, Game HUD with the F1 debug overlay, Damage Numbers). Afterwards the scene is open, the Level is selected, the Map Editor is open on the **Paths** tool and the wizard lists the next steps (with buttons for the Map Editor, Unit Workshop, Wave Timeline, Validate and Dry Run).

The result has no Validator errors or warnings and the Dry Run loses it without towers and wins it fortified and on its starting gold. Headless: `NewLevelBuilder.Create(new NewLevelSettings { ... })` (it replaces the open scenes; `NewLevelBuilder.Validate` returns the first problem with the settings).

---

## Map Editor

One window for turning a painted map into a level: background, curved paths, build slots, wave-call buttons, then Validate, Dry Run and Bake. It works in the Scene view (2D) on the scene's **Level Authoring**; every edit supports Undo and marks the scene dirty. Paths are drawn by hand – the editor does not try to detect roads in the image.

### Make a level from a painted map in 5 minutes

1. **Scene.** Run **Tools > 2D Tower Defense Maker > New Level** (pick your map as the Background) – it creates the scene with the 2D Tower Defense Maker rig (Simulation Runner, Level View, camera controller, HUD), a **Level Authoring** with a Level Asset, one path and six build slots, and opens this window. Or duplicate a sample scene (for example `Samples/Basic/BasicSample.unity`) and delete or edit its paths and build slots.
2. **Background.** Open **Tools > 2D Tower Defense Maker > Map Editor** and drop your map Sprite (or Texture – it is re-imported as a Sprite) on the drop area. The map becomes the Level View's ground art, the game camera is clamped to the map rectangle, and the Scene view switches to 2D and frames it. Check the size line (`Image 1920×1080 px · 100 px/unit · world 19.2×10.8 units`).
3. **Paths.** Press **P** (Paths tool) and **N**, then click along the road **from the entrance to the exit**: a handful of clicks at bends is enough – the path is a smooth curve through your points, sampled into simulation nodes every `Node Spacing` units. Drag points to fine-tune, Shift+click on the road to insert, Ctrl+click to delete. Set **Lane Count** / **Lane Spacing** until the drawn road band (lanes plus the Level View's road padding) matches the painted road; drag the white side handles of a selected point to widen or narrow the road there. Press **N** again for the next path; **[** / **]** switch paths.
4. **Build slots.** Press **B** and click where towers may stand. Each new slot gets its rally point on the nearest point of the nearest road. Pick a **Preview Tower** to see its range ellipse at the cursor and around new slots. The ghost turns orange when a slot would overlap a road or another slot. Use **Align X/Y**, **Spread X/Y**, **Snap**, **Duplicate** and **Delete** on the selection.
5. **Wave-call buttons.** Press **C** and drag the yellow ring of each entrance to where the HUD should show its call button (Ctrl+click resets it to just ahead of the entry).
6. **Test.** **Validate** runs the project check and shows the result below the toolbar; **Open list** beside the summary opens the full Validator list next to the Map Editor. **Dry Run** simulates the level with the scene geometry (summary in the window, full report in the Console); **Bake to Level Asset** writes the scene paths and slots into the Level Asset (Undo works on the asset too). Press Play.

### Background

| Setting | Effect |
|---|---|
| Drop area / **Map Sprite** | Sets the Level View's painted ground (Generated ground style). Textures are switched to Sprite import. |
| **Pixels Per Unit** | Re-imports the texture at a new scale; the world size follows (`pixels / PPU`). |
| **Pivot Position**, **Center On Origin** | Where the map sits in the world. |
| **Keep alignment** (on by default) | When the map is replaced by an image of another size, its pixels-per-unit changes or it is re-centred, every path point (curve controls and nodes), lane width, node spacing, build slot, rally point and wave-call offset is mapped from the old map rectangle to the new one, so everything stays on the painted roads. One Undo step reverts the geometry (the texture import setting itself is not undone). |
| **Fit camera bounds to the map** | Clamps the `TDCameraController` to the map rectangle (fixed bounds). **Fit Camera Now** does it once. |
| **Show map in Scene view**, **Opacity** | An edit-mode preview of the map (never saved into the scene, removed before Play). Lower the opacity to see your lanes over a busy painting. |
| **Lock map** | Unlock to drag the map with the **Map** tool (M) – for lining the painting up with existing geometry. |

**Recommended backgrounds.** Paint at **16:9**, **1920×1080 to 3840×2160 px**, and choose texture compression appropriate for your target build. Keep **one pixels-per-unit value per level** and decide it before drawing paths – all level coordinates (paths, slots, rally points, ranges, speeds) are **world units**, so the PPU decides how big a tower range or an enemy step is on your painting. The window shows a non-blocking hint when the image is not 16:9, is larger than 4096 px, is down-scaled by its Max Size or is imported uncompressed (with a memory estimate).

### Paths

- **Curve mode** (default for new paths, the `Smooth Curve` toggle per path): you edit control points; the path is a centripetal Catmull-Rom curve that passes through every control point and is sampled into the simulation's node list at `Node Spacing` (each span gets `round(length / spacing)` equal steps). The entry is the first control point and the exit the last. Per-point lane widths are interpolated along the curve.
- **Polyline mode**: the original point list, used as it is, with `Entry Node` / `Exit Node`. Existing paths stay polylines; switching a polyline to curve mode seeds the control points from its points (entry to exit), so the shape is kept. Switching back keeps the generated nodes.
- The path list renames (type in the row), reorders (▲▼ – waves refer to paths by **index**) and deletes paths. Clicking another path's line in the Scene view selects it.
- Every path shows its road band, all sub-lanes, direction arrows, `ENTRY` / `EXIT` markers and its wave-call button.
- **When the path ends** chooses what enemies do at the end of the selected path: **Leave the level**, **Walk on to** another path or **Tunnel to** another path, with **Next Path** and **Seconds Inside**. When you choose a link, the path with the nearest start is suggested. Walk links are drawn as a dashed line with an arrow, tunnels as two gates of the same colour with a dotted line and the seconds.
- **Split Path Here** cuts the path in two at the selected point and links the halves with a tunnel. Then move the start of the second half to where enemies should come out. See [Caves, doors and joined roads](path-links.md).
- A path that is only reached from another path shows `FROM #n` instead of `ENTRY` and has no wave-call button, unless a wave group spawns on it.

### Camera framing and larger maps

The **Camera Framing** section edits the level's framing (Level Asset, or a scene override on Level Authoring): **Fit Whole Map** (default – the whole map on one screen, no player pan or zoom), **Fit Height Scroll Horizontally**, **Fit Width Scroll Vertically** or **Fixed View Size**, the **Start Focus** and an optional **Intro Pan** along the first path. With **Show start screen** on, the Scene view draws the first screen of the level as a green rectangle for the chosen reference aspect (16:9 by default; 16:10, 21:9, 4:3), using the same math as the game camera – so you see what fits on screen before pressing Play. For a scrolling level, paint the map wider (or taller) than 16:9 and keep the same pixels-per-unit; see [Presentation](presentation.md) for the camera inputs.

### Shortcuts (Scene view while a Map Editor tool is active)

| Key / input | Action |
|---|---|
| **M / P / B / C** | Map, Paths, Slots, Wave Call tool |
| **Esc** | Deselect, then turn the tool off |
| **G** | Toggle grid snap (step in the window) |
| **N** | Start a new path with the next click |
| **[ / ]** | Previous / next path |
| Click | Paths: add a point at the end (or a new path's entry). Slots: place a slot (or select one) |
| **Shift+click** | Paths: insert on the road (away from it: add before the entry). Slots: add to / remove from the selection |
| **Ctrl+click** (Cmd on macOS) | Delete the point / slot under the cursor; Wave Call: reset the button |
| Drag | Move points, slots (the rally point follows the road when that option is on), rally squares, wave-call rings, lane width handles |
| **Delete**, **Ctrl+D**, **F** | Delete the selected point or slots, duplicate slots, frame the selected point |

The same list is in the window's **Shortcuts** section. With the Map Editor's Paths/Wave Call tool active, the Path Authoring inspector only draws (the window owns the handles); with the Slots tool active, the Build Slot inspector's rally handle is hidden.

Scripting: the operations behind the window are public in `MapEditing` (create paths and slots, auto rally, align, remap, bake) and the curve math in `PathGeometry` (runtime assembly).

---

## Path and lane editor

Select an object with **Path Authoring**. The Scene view shows the centre line with direction arrows, all generated sub-lanes, `ENTRY` / `EXIT` markers and (optionally) build slots with their ranges.

| Input (Scene view) | Action |
|---|---|
| Drag a point | Move it |
| **Shift+click** | Add a point at the end; on a segment, insert a point there |
| **Ctrl+click** (Cmd on macOS) | Delete the hovered point (a path keeps at least two) |
| **Delete** | Delete the selected point |
| **Ctrl+D** | Duplicate the selected point |
| **F** | Frame the selected point |
| **Esc** | Deselect |
| Drag the white side handles | Override the lane width at that point (snaps back to default when equal) |

Inspector:

- **Lanes**: `Lane Count`, `Lane Spacing`, `Entry Node`, `Exit At Last Node` / `Exit Node`.
- **When The Path Ends**: `Enemies`, `Next Path`, `Seconds Inside` ([Caves, doors and joined roads](path-links.md)).
- **Scene Editing**: `Snap` toggle and `Step` (stored in editor preferences).
- **Points** list with per-point `Lane Width`, plus **Reverse** (swap direction) and **Reset Widths**.
- **Build Slots / Ranges** toggles show every build slot, its rally point and tower ranges while you edit paths.

All edits support Undo.

## Build slot handles

Select an object with **Build Slot Authoring**:

- Drag the **Rally** handle to set the default rally point.
- Set `Preview Tower` to draw its attack range and rally radius; the inspector shows the resulting ellipse size and warns when the rally point lies outside the rally radius (the simulation would pull it back onto a lane inside the ellipse).
- **Reset Rally** and **Use Level Y Scale** (copy the scene's Y scale to the gizmo).

---

## Wave Timeline

Open with **Tools > 2D Tower Defense Maker > Wave Timeline**, from the Level or Level Authoring inspector, or by double-clicking a wave issue in the Validator. Works on a Wave Set or on the Wave Set of a Level asset. `Follow` keeps it in sync with the Project selection; path names come from the first level that uses the wave set.

**Layout**

- Left: list of waves with per-wave totals (units, total HP, gold, duration, auto delay) and **+**, duplicate, ▲ / ▼ (reorder), **−** buttons.
- Centre: one row per group (sorted by path). Each spawn entry is a bar from its start to the end of its last interval, with a tick per spawned unit, coloured by enemy.
- Right: inspector for the selected wave, group or entry (including **Add Entry**, **Duplicate**, **Delete Group**, ◀ Earlier / Later ▶, **Select Enemy Asset**, and warnings for missing enemies or invalid lanes).
- Footer: totals for the whole wave set.

**Mouse**

| Input | Action |
|---|---|
| Click a bar | Select the entry |
| Drag a bar | Change the entry's start delay |
| **Alt**+drag a bar | Change the group's start delay |
| Drag a bar's right edge | Change the interval |
| **Shift**+drag the right edge | Change the count |
| Click an empty row | Select the group |
| Double-click an empty row | Add an entry at that time |
| Mouse wheel | Scroll rows |
| **Shift**+wheel | Scroll time |
| **Ctrl/Cmd**+wheel | Zoom time around the cursor |

**Keyboard**

| Key | Action |
|---|---|
| ← / → | Nudge the selection by the snap step |
| Page Up / Page Down | Previous / next wave |
| Delete | Delete the selected entry (or group) |
| Ctrl+D | Duplicate the selected entry (or group) |
| F | Fit the wave to the view (also the **Fit** button) |
| Esc | Clear the selection |

Toolbar: `Snap` with steps 0.1 s / 0.25 s / 0.5 s / 1 s, **Fit**, **Ping**. If a level has no wave set, the window offers **Create Wave Set For …**. All edits support Undo.

Timing shown on the timeline matches the simulation: the first unit of an entry appears one interval after the entry starts, and an interval of 0 means one unit per tick.

### Endless preview

When the level has **Endless Rules**, the wave list ends with an **Endless** row (`generated · until defeat`, or `generated · N more waves` with a wave cap). Click it to replace the timeline with **Endless (generated)**, a read-only table of the next generated waves: wave number, **BOSS** tag, budget, units, health and bounty multipliers and the count of each enemy. The right panel (**Endless Preview**) has the **Seed** (the open scene's Simulation Runner seed by default; **Use Scene Seed** resets it), **Waves shown** (**−** / **+** in steps of 5, 1–50), **Refresh**, a summary of the rules and **Select Endless Rules**. Editing shortcuts are off while the preview is shown. See [Endless mode](endless.md#preview-in-the-wave-timeline).

![Wave Timeline: the Endless row and the generated waves table](assets/images/wave-timeline-endless.png)

---

## Upgrade Tree

Open with **Tools > 2D Tower Defense Maker > Upgrade Tree** with a Tower asset selected (or from the Validator). It shows the whole tree containing that tower: build tier → levels → branches.

Each node shows: name, `BUILD` / `LEVEL n` / `BRANCH`, template id (and "barracks"), **Cost**, **Invested** (cumulative cost along the path from the root), **Sell** (after wave 1, and full refund before wave 1), and **≈DPS / Range**. Cycles are highlighted. The side panel lists the selected tier's purchasable abilities with their rank costs.

Sell values use the `Refund Share` of the first Level asset whose tower trees contain the tier (the default 0.6 when no level contains it); the panel names the level used.

| Action | How |
|---|---|
| Edit a tier | Click the node; edit it in the side inspector |
| Select the asset | Double-click the node, or **Select Asset** |
| Add next level / branch | **+** on the node's right edge, or **Add Next Level** / **Add Branch**. A new tower asset is created next to its parent and linked. |
| Unlink | **Unlink From Parent** (the asset is kept) |
| Navigate | **Go To Root**, `Follow`, **Refresh** |

The side panel (inspector included) no longer scrolls sideways: its content shrinks and wraps to the panel width, so the horizontal scrollbar of earlier versions is gone. Select a tower, then a node, and resize the window to check it.

---

## Spell Editor

**Tools > 2D Tower Defense Maker > Spell Editor** edits `SpellAsset`s in a maker window of its own (it opens beside the other maker windows) instead of the Inspector: a list on the left, one grouped form on the right and, in a wide enough window, a preview column.

- **List** – every spell in the project by display name, with a colour dot, `kind · cooldown · id` and a red **no payload** tag for a spell that would bake nothing. The search field matches display name, asset name and spell id; **Follow** (on by default) keeps the Project selection in sync. **New** opens the same name-and-folder dialog as the Unit Workshop (it does not suggest the package folder), **Duplicate** gives the copy its own spell id, and **Delete** names the levels that use the spell before deleting it.
- **Form** – Identity, Cast Rules, Targeting (including the custom **Point Rule**), Reinforcements, Strikes (damage per strike and the impact payload, with **Custom Action (impact)**), Area Effect (titled **Residual Area (optional)** for non-area kinds), Presentation (cast VFX and the cast cue with **Play** / **Stop**) and **Other Fields**, which shows any `SpellAsset` field the sections above did not claim, so a field added by a later version still appears. Sections remember whether they are collapsed. Every field is bound to the asset's `SerializedObject`, so Undo, the dirty flag and custom property drawers behave as in the Inspector.
- **Preview** (window at least 980 px wide) – the accepted lane band, the area radius, and the formation or strike spread drawn around the aim point, a numbers summary (cooldown, unlock wave, point rule, payload, damage per cast) and the levels that list the spell; click a level to select and ping it. The example strike points are a golden-angle spiral for illustration, not the game's random placement.
- **Status line** – the Validator's spell checks, a trial bake of the asset (which also catches a custom point rule or impact action that returns nothing) and window-only checks such as a reinforcement with no unit, an area with neither an effect nor a pulse, an impact payload that is disabled while it carries a custom action, a spell id used twice, or a spell no level uses. Errors first, eight lines at most; a green ✓ means nothing to report.

Spells have no gold cost or charge count in the data model; a cast is limited by its cooldown and its unlock wave, which the form states.

## Content JSON

Content can leave and re-enter a project as JSON, for version control, review or moving content between projects. The format is `TDMakerContent` (`formatVersion` 1): one entry per asset with its guid, path, type, assembly, schema versions and serialized fields. Enums are written as names, references as `$ref` objects (guid, local id, path, type, name), and schema-version fields are lifted out of the field list. `[HideInInspector]` fields are kept so a migration can still read them, and the output is deterministic: assets sorted by path, declaration order inside an object, two-space indent, LF line endings, invariant numbers.

- **Export.** Select maker assets and use **Tools > 2D Tower Defense Maker > Content > Export Selected to JSON…** – it asks whether to include references (on by default: every maker asset the selection points at, while art and audio stay references) and whether to export only the selection, then writes a UTF-8 file. The Project window's **2D Tower Defense Maker > Export to JSON** does the same from a right-click. Any asset with an asset schema can be a root; a selection with none disables the menu.
- **Import is two steps: a plan, then Apply.** **Tools > 2D Tower Defense Maker > Content > Import JSON…** opens the import window: choose the file, optionally set a **Target folder**, press **Reload plan** and read the plan. Nothing is written while planning, so the plan can sit there as long as you like.
- **The plan** matches each entry to an existing asset (same guid, else the same path with the same type – a different type at that path is rejected) or marks it as a creation, builds a temporary copy, fills it field by field, resolves references (guid and local id, then path, then other entries of the same file), runs the asset schema upgrade on the copy, and lists every field change, every reference it could not resolve and every warning. A single rejected entry blocks the whole import.
- **Gates.** A file from a newer `formatVersion` is refused (*made by a newer 2D Tower Defense Maker*), an unknown asset type is refused with the type, the asset name and its path, and an entry whose schema version is newer than this build is refused.
- **Missing fields.** A field that the file does not contain gets its default value, also on an existing asset. The plan lists these changes, so check it before **Apply** when the file comes from an older version.
- **Unknown keys** are looked up through `[FormerlySerializedAs]` on the target type and applied to the renamed field (array elements included); a key with nothing to match is dropped with a warning.
- **Apply** refuses to run when a target asset changed after the plan was made, then imports in one undo group named *Import Content JSON*: new assets are created first, existing ones are updated in place (keeping their guid and name), and the project is saved. **Ctrl+Z** restores the previous field values; created files are not removed by Undo, which is why the window keeps a **Delete created assets** button (also `ContentJson.DeleteCreatedAssets`).
- **Missing references** are reported. An update keeps the value the asset already had unless **Clear references the file cannot resolve** is on; a new asset gets an empty field.
- **Copy report** puts the same text on the clipboard for a review or a bug report. From code, `ContentJson.Export`, `Plan` and `Apply` drive the same pipeline for batch tools.

---

## Unit Workshop

One window for enemies, heroes, soldiers, towers, projectiles, status effects and spells: find them, make them from presets, see them move, edit them on flat tabs, read what they are worth and try them against your towers.

| Panel | What it does |
|---|---|
| **List** (left) | Every 2D Tower Defense Maker unit asset, grouped by type. Search (name, display name, id, effect family), type filter, tag-bit filter, towers on/off. Click, Ctrl+click and Shift+click select; several assets of one type are edited together (numbers show "—" when they differ). `*` marks unsaved changes. **Used by** lists the levels (buildable, hero, spell), wave sets (wave numbers and counts), towers (upgrade, barracks soldier, projectile) and other assets that refer to the active asset. |
| **Toolbar** | **New ▾** (presets, projectile, status effect, spell), **Duplicate** (gives the copy its own id), **Rename**, **Delete** (asks first and says how many references will be cleared), **Save**, **Ping**, **Sandbox ▶**. |
| **Preview** (middle) | Walk / Idle / Attack / Hurt / Death from the art set entry (same frame rates, hop and death hold as the game), speed and zoom, a 1-unit grid with the pivot cross and the ground line, the health bar at its real height and width. The action buttons and the Play / Pause, Restart and Grid controls are drawn in the maker's segment style, so the selected action is unambiguous in both editor skins. **Moving right / left** flips the direction; **Art faces LEFT** is the entry's `Faces Left` – the unit must look where it walks in both directions. Units without art show their generated shape; prefabs with an Animator list their clips. Projectiles fly from a tower to a target with their speed or flight time, arc, trail and impact flash; status effects show their tint and pip; spells their target ellipse. Below: quick numbers and checks. |
| **Basics** | Health, defenses, speed, gold, lives, flying, blocking (heroes: vitals and experience; towers: cost, targeting, upgrades, barracks). Projectiles, effects and spells show all their data as one flat form. Fields no tab claims appear under **Other**. |
| **Attack** | A melee card and one card per ranged attack (reorder, remove, add) with the damage block, target types, the timing fields (`Strike Delay`; `Release Delay`, `Extra Shots`, `Shot Interval`; see [Attack timing](authoring.md#attack-timing-delay-and-bursts)) and the projectile: pick one or press **New** to create it next to the unit, and edit its data in place. |
| **Mechanics** | Cards instead of nested foldouts. Traits (regeneration, melee evasion, reflection, aura, split on death with optional successor rules, return on the spot), on-melee-hit payloads (status effect, impact payload, life steal) and ordered timed actions (ranged attack, self buff, summon, area, chain, multi-target, trap, mine field, raise remains, beam, path transfer, custom action). **+ payload ▾** combines payloads in one action. Cards show computed hints: total health over all returns and time on the road, mines armed after the throw and how many lie on the road, cast plus rise time of a raise; problems (an empty placement band, a lifetime shorter than the arming, a raise without a unit) appear inside the card. Heroes and towers: a **Companions** card (unit, slots, escort or follower, refill) with mode/unit checks. Heroes: skills with ranks (points, level, passive stats, actions). Towers: purchasable abilities with ranks and **+ Mine-laying ability** (a ready two-rank mine field). |
| **Effects** | Status immunities, tag bits, the effects each hit applies (editable in place), **+ New effect**. |
| **Look** | View settings, the art set entry of this view key (created on request), frame arrays, `Attack Release Frame`, release point, up and down pictures ([Directional art](presentation.md#directional-art)), scale, health bar placement, **Art Faces LEFT**, and the frame drop area (below). |
| **Hero** | Skill mode, respawn, move rule, growth graph (experience, health and DPS per level), growth table, **Fill growth curve**, skill rank summary. |
| **Audio** | Spawn / attack / wind-up / hit / death cues with **Play** / **Stop**, VFX hooks, the launch / impact cues of the projectiles the unit fires, and the cast cue of spells that call this unit. Projectiles and spells show their own cues. |
| **Engagement** | Contact bias and row spacing, with a top view of the three blocker places around the enemy (rank 1 in front, ranks 2 and 3 below and above, pulled back by half the row spacing; ranks 4+ reuse them) for either walking direction. Soldiers and heroes are drawn against an enemy you pick. |
| **Stats** | See "Computed values" below. |
| **Sandbox** | See "Sandbox" below. |

### Bulk frame registration

Drop a sprite folder or several PNG files on the Look tab's drop area. Each file is sorted by its name: `walk`, `run`, `move`, `fly` → walk loop; `idle`, `stand`, `breath` → idle; `attack`, `atk`, `shoot`, `cast`, `slash` → attack; `hurt`, `hit`, `take hit`, `damage` → hurt; `die`, `death`, `dead` → death. The last number is the frame number (`Orc_Walk_003`, `walk (2)`, `1_ATTACK_005`, `goblinRun07`); a number right after the word is a variant (`Attack2_05`) and only the lowest variant is used. Files without an action word are reported as unsorted. The textures are set to Sprite, pivot bottom centre (the feet), no mip maps, compressed. Found sequences replace the entry's arrays; the idle sprite becomes the first idle (or walk) frame when the entry has none. The direction the art faces is never guessed: check **Art faces LEFT** in the preview.

**Views.** A whole word in the file name chooses the view of the entry ([Directional art](presentation.md#directional-art)):

| Word | View |
|---|---|
| `side`, or no such word | Side (the entry itself) |
| `up`, `back` | **Up** group (back view) |
| `down`, `front` | **Down** group (front view) |

Examples: `up_attack_0`, `Orc-Back-Walk (2)`, `goblinFrontRun07`.

- If the file name has no view word, the nearest subfolder name counts (`up/attack_0.png`). The dropped folder's own name counts only when it is nothing but the view (`up`, `02_back`). Files with two different views go to the side view.
- If an Up or Down group has no still picture yet, it gets its first idle frame, else its first walk frame.
- **A drop that contains only back pictures or only front pictures fills the side view**, and replaces the side frames that are there. The report says so. To add just an up or down group to an entry, drop its frames together with the side frames, or assign them by hand under **Directions**.
- Hurt and death frames exist once per entry: the side ones are used, else the front ones, else the back ones.
- Words inside other words (`backup`, `upgrade`) and action names are not views: knock back / down, stand up, standing up, get up, getting up, wake up, fall down / back, falling down / back, lie down, lying down, step back, power up, wind up, level up, back up. This also holds in camel case (`KnockBack`).

### Presets

Standard, Fast, Armored, Magic Resistant, Healer (permanent healing aura), Splitter (splits into a smaller enemy that is created with it), Flying, Boss, Melee Hero, Ranged Hero, Barracks Soldier, Necromancer (raises weak enemies from the bodies of the fallen; the raised enemy is created with it as `_Risen`), Revenant (returns once with half its health). A preset scales the project's median enemy and soldier (or built-in defaults) by ratios inside the balance bands: gold per health ×0.5–1.8 of the standard enemy, defenses in the low / medium / strong bands, hero experience steps ×3 then ×1.35. They are starting points; tune them against your towers with the Stats and Sandbox tabs.

### Computed values

The numbers follow the simulation's damage rules exactly for single-target hits without status effects: a hit rolls `ceil(lerp(min, max))`, an enemy keeps `floor(hit × (1 − reduction))` (soldiers: `hit − floor(hit × reduction)`), and the reduction is the matching defense minus pierce (explosion and electric use half the armor). Expected values average every integer roll.

- **Enemy:** effective health and hits of 10 for every damage kind; gold per 100 HP and per 100 effective HP; bounty density against the project's median enemy; for every tower tier in the project: hits of its strongest channel, seconds with every channel (and up to Blocker Capacity barracks soldiers), DPS and gold per 100 invested.
- **Hero:** per level experience, step ratio, health, armor, DPS, effective health and skill points; a level-1 duel against every enemy.
- **Soldier:** effective health, DPS against 0 / 50 / 90 % armor, a duel against every enemy.
- **Tower:** investment, DPS by defense, time to kill every enemy.
- **Checks:** defenses above 0.9, full reduction, zero speed, flying-but-blockable, bounty density outside ×0.5–1.8, experience steps outside ×1.1–1.6 (the first step up to ×3.5), units that cannot block, enemies that split into themselves.

### Sandbox

A straight lane, the towers you list beside it (any tier, unlimited gold) and a wave of the unit (`Count`, `Spawn interval`). Heroes and soldiers (a barracks of three) face an opponent enemy instead. **Run headless** plays it with a fixed seed and reports the outcome, spawned / killed / leaked, lives lost, kill time from spawn (average, fastest, slowest), damage taken by enemies and by soldiers or heroes, gold, damage / hits / kills per source and the final state hash – the same inputs always give the same table. **Buy tower abilities** buys every rank of the listed towers' abilities before the wave (mine fields only act once bought). When they happen, mines thrown and traps triggered, companions arrived (and refills), falls and finished rises, and bodies reserved and raised are listed too; a fall of a returning unit is not counted as a kill. **Play in temporary scene** opens an unsaved scene with the lane, the towers, views (with the Workshop's art set) and the debug HUD and enters Play mode; stop Play mode and discard the scene when done.

### Attack timing and direction preview

**Attack** in the preview plays the real timing of the attack: the frames, the release delay, every shot of a burst and the cooldown. Shots
leave from the entry's release point.

- **Timeline** under the preview: attack start, delay, one mark per shot, attack frames, cooldown and the current time. The cooldown mark changes to the
  warning colour when the last shot makes the attack slower. If the unit has several attacks, a button next to it shows the next one.
- **Towers with directions**: a target circles the tower and the picture follows it as in the game. Drag in the preview to place the target
  yourself; **Target circles** starts it again. The distance of the target is not the range to scale.
- **Units with up or down pictures**: **Side**, **Up** and **Down** choose the view. Melee fights and death always show the side.
- Ability attacks are not previewed. The Animator parameter `Direction` and the direction sprites of a prefab are not shown here either; check those in
  play.

### Turret preview

A tower whose view prefab has an **Aim Pivot** ([Turret towers](presentation.md#turret-towers)) is previewed as it is drawn in play: the prefab's own sprites in sorting order (art set frames are not used for prefab views). A dummy target circles the tower on a pale ring and now and then jumps elsewhere; the weapon follows it with the prefab's `Aim Turn Speed` and `Aim Angle Offset`, attacks with the timing of its ranged attack (each shot shows the recoil and a flash at the muzzle), and flips upright when aiming left if `Aim Flip When Left` is on. Hover the preview to aim at the mouse instead. With **Grid** on, a yellow cross marks the muzzle. A badge such as *Turret: turns 360°/s · muzzle set · recoil · flips left* sums up the setup, with the fire interval, recoil, offset and flip explained below it. The motion follows Play / Pause, Restart and the speed slider. The ring is not the tower's range to scale, and the short speed boost when a shot starts is not shown. Towers without an aim pivot keep the normal preview.

![Unit Workshop previewing the sample Ballista turret aiming left and firing](assets/images/workshop-turret.png)

### Shortcuts

Ctrl+N new · Ctrl+D duplicate · F2 rename · Delete delete · Ctrl+S save · Ctrl+F search · ↑ / ↓ move in the list (Shift extends) · Ctrl+1…9 tabs · Space play / pause the preview · M flip the walking direction · Numpad 1–5 preview action.

### Make an enemy in 5 minutes

1. **Create.** Open **Tools > 2D Tower Defense Maker > Unit Workshop**, select an asset in the folder where the new one should go, then **New ▾ > Enemy > Armored** (or any preset). The asset gets an id from its name and numbers scaled from your project's enemies. Press **F2** to rename it.
2. **Numbers.** On **Basics**, adjust health, armor and speed. Watch the quick numbers under the preview and the **Stats** tab: the tower table tells you how long each of your tower tiers needs to kill it; orange rows are slow or cannot hit.
3. **Look.** On **Look**, pick your art set (or **New**), press **Create entry**, then drop the folder with the unit's PNGs on the drop area. Play Walk / Attack / Death in the preview, press **M** to flip the direction and tick **Art faces LEFT** if the unit walks backwards. Set the scale and the health bar height.
4. **Special.** On **Mechanics**, **+ Add mechanic ▾ > Trait > Aura** (or a timed action) and fill in the card. On **Audio**, assign the hit and death cues and press **Play**.
5. **Try it.** On **Sandbox**, **Pick ▾** two or three tower tiers, set the count and press **Run headless**: killed / leaked and the kill times show whether the enemy fits the wave you have in mind; **Play in temporary scene** shows it in motion. Then add it to a wave in the **Wave Timeline** and press **Ctrl+S**.

---

## Inspectors with computed stats

Enemy, Tower and other template inspectors group fields in foldouts and show any extra fields under "Other". The identity header shows the resolved id and warns about duplicate ids.

| Inspector | Computed |
|---|---|
| **Enemy** | Effective HP (hits needed) against each damage kind; warnings for zero speed and full physical+magical reduction. Mechanics fields (`Tags`, `Behavior`, `Aura`) have their own group |
| **Tower** | Cumulative investment, sell value (after/before wave 1) and the refund share used (from the tower's level), range ellipse size at the scene's Y scale, garrison size and HP, DPS table for ranged attacks and for soldiers against several defense values; warnings for towers that do nothing and soldiers that cannot block |
| **Level / Level Authoring** | **Validate Bake**, **Wave Timeline**, **Validate Project**, **Write Scene Geometry To Level Asset**. The Level asset has an **Endless** group: the **Endless Rules** field, **Create Endless Rules** when it is empty (creates `<Level>_Endless.asset` next to the level, with the authored waves' enemies in the pool and the toughest as boss) and **Preview In Wave Timeline** when it is set ([Endless mode](endless.md#set-up-an-endless-level)) |

DPS and effective-HP values are approximations (averages; no rounding, status effects or incoming multipliers), marked with "≈".

---

## Project Validator

**Tools > 2D Tower Defense Maker > Validate Project** opens the hub on its **Project Check** page and scans every 2D Tower Defense Maker asset and the open scenes. The scan result and the issue counts stay on that page until you run another check.

The full issue list also opens as its own window: from the **Validate Project** buttons in inspectors (for example on a Level or Level Authoring), where it docks with the other maker windows, or floating next to the Map Editor from its **Open list** link.

- Filter by Errors / Warnings / Notes; click to select the asset, double-click (or Enter) to open the right tool (Wave Timeline for waves, Upgrade Tree for upgrade issues).
- **Run check** and **F5** re-run; arrow keys move the selection.
- Checks include: missing references; duplicate template ids and projectile view keys; enemies with zero speed or full immunity; towers that do nothing, list themselves, have empty or duplicate upgrade slots, upgrade cycles, or are not buildable in any level; soldiers that cannot block; zero rally radius; attacks with zero range or no target types; waves without groups or enemies; entries without an enemy; path/lane indices that do not exist; invalid paths (fewer than two points, entry not before exit, coincident points, overlapping lanes); links between paths without a target, to the path itself or in a loop, walk links over a gap wider than 1 unit and tunnels over 30 seconds ([messages](path-links.md#project-check-messages)); attacks whose last shot or strike does not come before the cooldown ends, and enemies that stand still for half of their attack interval or more while they shoot ([Attack timing](authoring.md#attack-timing-delay-and-bursts)); levels without waves, towers, paths or slots; failed bakes; rally points outside the rally radius; mechanics: enabled auras or pulses without a payload, auras that do not follow their unit, chains that cannot jump, multi-target health budgets with area damage.
- The **Scripting** category covers custom code: a scripting field (target selector, behavior, impact action, completion rule, movement policy, point rule, upgrade effect, module, ability action, template extension) that points at an asset whose script no longer exists – in the field and, for an asset file, on its own – a subclass that keeps runtime state in a field Unity does not serialize without implementing `IStateHashContributor`, and an impact payload that is disabled while it still carries a custom action. Scripting-base references are reported here once, with a fuller message, instead of twice. See [Scripting](scripting.md#determinism-rules).
- The **Endless** category checks Endless Rules: empty pools and entries, costs and weights, boss waves without a boss, call delay above auto delay, a first wave that unlocks nothing, and uncapped endless levels counted toward campaign stars. See [Endless mode](endless.md#project-check).

Headless: `TDMaker.Editor.ValidatorWindow.RunBatch` logs every issue (for `-executeMethod`).

---

## Upgrading assets after a package update

Every maker asset stores the data format it was saved with. Older assets still open: the package migrates a copy in memory while you work, and the file on disk keeps its old version until it is re-saved.

- **Validator → Data format.** Assets saved by an older release are **warnings**: *"<name> uses an older data format (v0); run Upgrade Asset Formats to save it in the current format."* Assets saved by a **newer** package are **errors**: *"…was saved by a newer version… it will not be modified. Update the package to edit it."* An asset with its own subclass track shows both versions, for example `v1 / subclass v0`.
- **Tools > 2D Tower Defense Maker > Upgrade Asset Formats** re-saves every outdated asset in the current format. It asks first and says how many assets it will re-save. The upgrade is a re-save, not an editor step you can undo: commit or back up the project before running it. Newer assets are skipped, and a read-only file (for example inside an immutable package) is reported as failed instead of being changed.
- **Project Overview → Project Check** shows the same notice in its summary block, below the counts, with an **Upgrade…** button. It runs the menu command and then re-checks the project.
- **Batch:** `-batchmode -quit -executeMethod TDMaker.Editor.AssetFormatUpgrade.RunBatch` runs the same upgrade without dialogs and logs `X upgraded, Y already current, Z newer (left untouched).` plus one error line per failed asset.

Your own assets can take part in the same pass: see [Versioning your own assets](extending.md#versioning-your-own-assets).

## Dry Run

**Tools > 2D Tower Defense Maker > Dry Run Level** runs the level headlessly and logs a report. It uses the selected Level asset, or the first Level Authoring in the open scene.

Three passes:

- **Undefended**: no towers, every wave called as early as possible – shows the total threat (a sound level is lost here).
- **Fortified**: unlimited gold; builds and upgrades towers on every slot (branch choice rotates by slot so each branch is also built near the entry; the report lists the final tiers reached), buys every ability, spawns heroes, moves them, spends skill points and casts ready spells.
- **Budget**: the level's real starting gold, spent by a simple greedy player – start the first wave after three seconds, let later waves arrive on their timers, build the next empty slot (slots in list order, buildable towers cycled per slot) until half the slots hold a tower, then buy the cheapest of the next build (counted double), upgrades and ability ranks; hero and spells assist as in the fortified pass. The line adds lives left, gold left and spent, final tiers and the lives at the start of every wave. A budget-pass victory provides one reproducible winning strategy; use playtesting to assess how clear and forgiving that strategy is for your players. Order your build slots from most to least important – the budget pass builds them in that order.

The report lists the outcome and time, waves, enemies (killed, lives lost), towers built and upgraded, soldiers, shots, damage, abilities, spells, summons, effects, a mechanics line (chains and links, multi-target hits, region pulses, shields raised and damage absorbed, impact payloads, displacements and knockback payloads), an advanced line (traps placed/armed/triggered and how they ended, beams with pulses, budget and end reasons, path transfers, reflections, life steal), ballistic accuracy per source (fired, landed, damaging, target already gone before landing, landed beside a live target with the average miss distance), heroes, any remaining enemies, and rejected commands by type. Release-mechanic counters list thrown mines, companions, temporary falls/finished rises and reserved/raised bodies; a temporary fall is not a final kill. Rejected commands point to content problems (for example a barracks whose rally point cannot reach a lane).

Linked paths and tunnels are played as in the game. The automatic player does not aim spells or heroes at enemies inside a tunnel.

The report header lists the simulation modules the run installed (`Modules: <id> v<version>, …`, with ` (faulted)` on any that failed) and one `fault: <owner> | <stage>/<member> | tick <n> | <ExceptionType>: <message>` line per distinct fault across all three passes. A module that throws while installing, or a hook that throws once, is therefore visible before you press Play ([Scripting – Fault policy](scripting.md#fault-policy)).

**Endless levels** run past their authored waves: to the cap, or – without a cap – for 30 generated waves or until defeat. Each pass then adds `Endless: reached wave N (generated K), <reason>` and one line per generated wave (up to ten) with its budget, units, health and bounty multipliers and a boss mark ([Endless mode](endless.md#test-with-dry-run)).

The range Y scale is the level's override when set, otherwise the open scene's `Simulation Runner` value (0.8 when there is none). Headless: `-executeMethod TDMaker.Editor.LevelDryRun.RunSample` runs every sample level (Basic, Crossroads, Winding Pass, Crossroads Endless, Hollow Hill); add `-dryRunLevel <asset path>` for one level asset. From code: `LevelDryRun.Report(levelAsset, out PassResult[] results)` returns the report and each pass' phase, stars, lives, time and waves.

---

## Play Level

**▶ Play Level** starts a level without finding its scene by hand. The button is on the **Map Editor** and **Wave Timeline** toolbars, at the end of the **Level** asset inspector, on the New Level wizard's result page, and in the Project window's right-click menu (**2D Tower Defense Maker > Play Level**, with a single level asset selected).

It saves the level (and its wave set), saves pending maker assets, asks to save modified scenes (Cancel stops it), and then:

- opens the saved scene that starts this level and enters Play mode. A scene counts when it references the level and its runner has **Start On Play** on, so the sample's menu scene is skipped in favour of the level's own scene. The level's own folder wins, then its parent folder (the wizard layout), then the first scene by path; the scene already open wins over all of them;
- or, when no saved scene does, builds a temporary unsaved scene with the game rig from the level asset and enters Play mode. The temporary scene uses the paths saved in the level asset, so **bake** paths drawn in the Map Editor to the level first; a level with no saved scene and no paths cannot be played this way: clicking explains that you need to bake the paths or open the level's scene, and stops.

Stopping Play mode opens the scenes that were open before, unless the level's own scene was already being edited (then nothing is restored). The button is disabled, with the reason in its tooltip, while playing, while scripts compile, and for a level that is not saved as an asset.

Saves written while a Play Level session runs go to `<project save folder>/PlayLevel/` in the editor, so a test play never mixes with the campaign saves of the project ([Campaigns – Where saves live](campaign.md#where-saves-live)). **Tools > 2D Tower Defense Maker > Clear Play Level Saves** deletes them after a confirmation that counts the files.

---

## Permanent upgrade shop

**Tools > 2D Tower Defense Maker > Upgrade Shop** edits ordered track/rank columns, a back-loaded star-price curve and stat/mechanic/template-swap effects, with validation and before/after stat previews. Link the shop on the Campaign asset; the world map then offers **Upgrades**. See [Campaigns, Progress and Saves](campaign.md#the-star-upgrade-shop) for purchases, Undo Changes, Reset All, save integration and battle snapshots.

## Sample generator

**Tools > 2D Tower Defense Maker > Samples > Regenerate Sample Content** (re)creates every generated sample: `Samples/Basic` (data assets and `BasicSample.unity`), `Samples/Crossroads` and `Samples/WindingPass` (their own data plus references to the Basic towers, enemies, hero and spells), the Ballista turret tower (`Samples/Basic/Data/Tower_Ballista.asset` and `BallistaView.prefab`), `Samples/Endless` (`EndlessLevel`, its `EndlessRules` and `EndlessSample.unity` on the Crossroads map), the Longbow Post (`Samples/Basic/Data/Tower_Longbow.asset`), `Samples/HollowHill` (its level, waves and `HollowHillSample.unity`) and `Samples/Demo/DemoSample.unity` (title, save slots, world map and result flow over the three levels, with the sample campaign `Samples/Demo/Data/SampleCampaign.asset` and its map image `Samples/Demo/Art/world_map.png`; the scripts in `Samples/Demo/Scripts` are not generated). Re-running updates generated assets in place, including customized sample data. Keep your own game content outside the package folder. Headless: `TDMaker.Editor.SampleContentGenerator.Generate()`.

## Creating and checking content

- New Unit Workshop assets clear the active list filters and are selected and scrolled into view. When a user-created level is open, its Data folder is the first save-folder suggestion; packaged sample folders are not the default.
- **Create > 2D Tower Defense Maker > Scripting > …** writes one of the ten scripting skeletons (simulation module, ability action, template extension, target selector, status effect behavior, impact action, completion rule, movement policy, point rule, upgrade effect) into the current Project folder; once it compiles, the class appears in the matching field's **New ▸ Custom** menu. See [Scripting](scripting.md#getting-started).
- **Create > 2D Tower Defense Maker > Simulation Module Set (Project Default)** creates or selects `Assets/Resources/TDMakerModules.asset`, the module list every level installs first; the menu always uses that path because it is the only one the loader reads.
- Every scripting field draws a **New** button next to the object field: `Custom ▸ <your class>` creates `<Owner>_<Type>.asset` next to the owning asset and assigns it (undoable), and **New script…** writes a skeleton. A reference whose script is gone shows as *Missing (Mono Script)* with a HelpBox in UI Toolkit inspectors.
- A Wave Timeline group's **+** opens an enemy picker before adding the entry. Count and Interval are copied from the previous entry, and the operation supports Undo. Double-clicking an empty group row uses the existing copy-entry workflow.
- Map Editor keeps Validate/Dry Run controls and their latest summaries at the top of the window. **Open list** beside the summary opens the full Validator list next to the Map Editor without covering it. The separate all-slot **Auto Rally** action asks for confirmation and supports a single Undo step.
- **Sample kit** refers to existing sample units. Disabling **Use Sample Sounds** does not remove audio references already stored on those shared units. For content independent of Samples, choose **Fresh starter assets** and leave sample sounds off.

## Authoring screenshots

These are actual editor captures. The Unit Workshop and Map Editor use their standard window sizes.

### Unit Workshop: attacks and preview

![Unit Workshop with an enemy selected: asset list, sprite preview and the Attack tab form](assets/images/workshop.png)

### Paths and build slots

![Scene view with editable paths, entrances, exits and construction slots](assets/images/map-paths.png)

![Map Editor path and slot controls](assets/images/map-editor.png)
