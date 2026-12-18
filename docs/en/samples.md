# Sample gallery

The optional **Samples content** includes original vector artwork and five playable sample scenes (Sample Game, Basic Battle, Crossroads, Winding Pass and Crossroads Endless). Include it during import, or install the separate Samples archive after the Maker when using split archives. Then open **Tools > 2D Tower Defense Maker > Samples > Browse Samples** (the hub's **Samples** page). The Maker works without these examples; see [Maker and Samples](package-layout.md) for folder selection. Import **TMP Essential Resources** once before playing. These images show the included package samples.

## Battle HUD

![A sample battle with two compact hero cards, towers and spell buttons](assets/images/battle.png)

Build towers on the marked slots, upgrade them into branches, command the heroes and use spells. Low hero cards show a portrait, name, level, health and experience, with a border around the selected hero. The sample HUD uses Inter and separate padded text regions for button titles and prices. See [Presentation](presentation.md) to replace the theme, fonts and artwork.

## Crossroads Endless

![The Crossroads Endless sample: build menu with the Ballista (85 gold) next to the other towers, and two Start Wave buttons](assets/images/endless-build-menu.png)

Open `Assets/TDMaker/Samples/Endless/EndlessSample.unity` (or **Crossroads Endless** on the hub's **Samples** page) and survive as long as you can. The level uses the Crossroads map, towers, heroes and spells, opens with two short authored waves and then generates waves without a cap until you lose. Its rules (`Samples/Endless/Data/EndlessRules.asset`) use the default growth values; the pool starts with the two weakest enemies and adds tougher ones from waves 4, 7 and 10, and every fifth generated wave brings the Bulwark as a boss. The result screen shows the wave reached and your best wave, kept in a local record file. The level is not part of the sample campaign. See [Endless mode](endless.md).

**Ballista.** The level also offers the **Ballista**, a one-tier turret tower that fires slow, heavy armor-piercing bolts. Its weapon turns to track the target, bolts leave from the tip of the weapon, the weapon kicks back when it fires and stays upright when aiming left. Its view prefab `Samples/Basic/Data/BallistaView.prefab` is the reference for your own turrets ([Turret towers](presentation.md#turret-towers)); open `Tower_Ballista` in the Unit Workshop to see the [turret preview](editor-tools.md#turret-preview).

## Title and campaign flow

![The package sample title screen](assets/images/title.png)

Open `Assets/TDMaker/Samples/Demo/DemoSample.unity` for the title, save slots, campaign map and three battles. The sample is included in the package. See [Quick start](quick-start.md) and [Campaigns](campaign.md).

## Permanent upgrades

![The campaign star upgrade shop](assets/images/shop.png)

Spend campaign stars on ordered upgrade tracks, inspect each rank and undo or reset purchases. Configure the content through the upgrade shop assets. See [Campaigns and upgrades](campaign.md).
