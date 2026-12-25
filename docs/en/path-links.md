# Caves, Doors and Joined Roads

By default, enemies leave the level at the end of their path and cost lives. A path can also **continue on another path**.
There are two kinds of link:

| Link | What enemies do | Use it for |
|---|---|---|
| **Walk** | Walk on to the start of the next path, in view the whole way | Two roads that join, or several entrances that share the last stretch |
| **Tunnel** | Disappear at the end of the path and come out at the start of the next path after some seconds | Caves, doors, bridges you cannot see under, portals |

![The Hollow Hill sample: an enemy goes into the left cave while another comes out of the right one, and two roads join in front of it](assets/images/hollow-hill-cave.png)

Links are data, so they need no code. They run the same way in **Dry Run**, **Play Level** and a build. A level without linked
paths behaves exactly as before. The sample level [Hollow Hill](samples.md#hollow-hill) uses both kinds.

## Where the link is set

A link always goes from the **end** of one path (its exit node) to the **start** of another (its entry node). Several paths may
continue on the same path. A path has one next path; it cannot fork.

| Where | Fields |
|---|---|
| **Map Editor**, Paths tool, selected path | **When the path ends**: **Enemies** (`Leave the level`, `Walk on to`, `Tunnel to`), **Next Path**, **Seconds Inside** |
| **Path Authoring** inspector | **When The Path Ends**: **Enemies** (`None`, `Walk`, `Tunnel`), **Next Path**, **Seconds Inside** |
| **Level** asset, `Paths` list | `Connection`, `Next Path` (path number, counted from 0), `Tunnel Seconds` |

Use the **Map Editor** to set up links. In a scene, **Next Path** is a reference to the other path object. The Level asset stores a path
number instead.

![When the path ends in the Map Editor: Tunnel to, next path and seconds inside, with Split Path Here below](assets/images/map-editor-path-end.png)

## Join two roads

1. Draw both roads in the [Map Editor](editor-tools.md#map-editor). End the side road where it meets the main road.
2. The next path always begins at **its own start**. To join a road half way, first split the main road at the meeting point
   with **Split Path Here** ([below](#put-a-cave-or-door-in-the-middle-of-a-road)). Then set the first half to **Walk on to**
   the second half, because a split makes a tunnel at first.
3. Select the side road and set **When the path ends** to **Walk on to**, with the second half as **Next Path**.
4. Put the end of the side road on the start of the next path, or close to it. Enemies walk straight across the gap. Project
   Check warns when the gap is wider than 1 unit.

![Scene view: a walk link with a dashed arrow, a tunnel with two gates and its seconds, and a freshly split path whose gates are still at the same place](assets/images/path-links-scene.png)

The Scene view shows a walk link as a dashed line with an arrow. On the generated ground, a small gap is filled with a piece of
road. On a painted map, paint the join yourself.

Enemies keep their lane number. If the next path has fewer lanes, the number wraps around (lanes count from 0, so
lane 2 becomes lane 0 on a two-lane road).

## Put a cave or door in the middle of a road

1. In the Map Editor, press **P** and select the path.
2. Select the point where enemies should disappear. If there is none, **Shift+click** the road to insert one.
3. Press **Split Path Here**. The path is cut in two and the halves are linked with a tunnel of 2 seconds. This is one Undo step.
4. **Move the second half apart.** Right after a split, the entrance and the exit are at the same place, so enemies would vanish and
   return on the same spot. Drag the first point of the new path to the place where enemies should come out, and delete or move the
   points that lie inside the hill.
5. Set **Seconds Inside** on the first half. A natural value is the hidden distance divided by the enemy speed.

What a split keeps and changes:

- The first half keeps its name, its path number and its wave groups. Waves do not change.
- The second half is a new path at the **end** of the path list, so no other path number changes. It takes over what happened at the
  old end: leaving the level, or a link.
- You can split at any point between the entry and the exit, not at the ends themselves.
- On a curved path, the curve can change a little next to the cut. Check the road there.
- **Path destinations** of abilities (transfer actions, `Impact > Use Transfer`) that pointed at a node behind the cut are now out of
  range. Project Check reports them as errors. Point them at the new path.

You can also link two separate paths: draw the road to the cave and the road out of it, then set **Tunnel to** on the first.

In the Scene view, a tunnel has a filled gate at the entrance and an open gate in the same colour at the exit, with a dotted line
and the seconds between them.

## Rules while an enemy is hidden

An enemy inside a tunnel is alive but off the map.

| Topic | Rule |
|---|---|
| **Time** | The enemy stays inside for exactly `Seconds Inside` of game time. Speed, slows and stuns do not change it. Pause and game speed apply as usual. |
| **Targeting** | Towers, soldiers, heroes, spells and abilities cannot target it. |
| **Damage and healing** | None, from any source. |
| **Status effects** | No new effects. Effects it already has are paused and continue at the exit with the time they had left. |
| **Actions** | It does not attack, use abilities, regenerate or summon. Its aura is paused. |
| **Blocking** | Soldiers and heroes that were blocking it are released when it goes in. |
| **Shots in flight** | A shot that was following it loses its target. It does not follow the enemy again at the exit. |
| **Moving it** | Knockback and path transfers have no effect. |
| **Waves and victory** | It still counts as a living enemy. The level is not won while one is inside. It cannot cost lives while inside. |
| **Target priority** | **First** and **Last** use the remaining road length. A tunnel adds no length; the gap of a walk link does. |
| **HUD** | It cannot be clicked. If it was selected, the selection is cleared when it goes in. |

At the exit it starts on the next path's entry node and walks on from the next simulation tick. Flying enemies use links in the
same way.

Projectiles the enemy fired before it went in keep flying, and areas already lying on the ground stay where they are.

## Waves, entrances and exits

- A path that only continues another path is not an entrance. It has no entrance arrows and no wave-call button. It gets them if a
  wave group spawns on it directly.
- The end of a linked path is not an exit and has no exit flag. Enemies cost lives at the end of the last path.
- [Endless](endless.md) waves enter only on paths that no other path continues on.
- The camera start focus **First Exit** and the **Intro Pan** follow the first path through its links to the final exit.

## What players see

An enemy fades and shrinks a little as it goes in (about 0.25 seconds) and does the reverse when it comes out. Its health bar, shadow
and effect icons are hidden with it. It never slides across the map. In a prefab view, parts that are not sprites (meshes, for
example) only shrink and then disappear, and a world-space canvas is not hidden.

`Level View` draws a picture at both ends of every tunnel, behind the units that walk in front of it. If the entrance and the exit
are at the same place, it is drawn once. Set the pictures on the [Art Set](presentation.md#art-sets):

| Art Set field | Meaning |
|---|---|
| `Tunnel Entrance` | Cave mouth or door. Put the sprite pivot at the centre of its ground line. Empty = a generated stone opening. |
| `Tunnel Exit` | Picture at the exit. Empty = the entrance picture. |
| `Tunnel Scale` | World scale of both pictures (default 1). Make the opening wide enough for all lanes and for your largest enemy. |

**Your map already shows the caves?** Turn off **Draw Tunnels** on the `Level View` component. Then end the first path inside the
painted opening and start the next path inside the other one. The switch covers all tunnels of the level.

**Sound and effects** are optional and empty by default:

- `Audio Cue Player > Mechanic Cues`: **Tunnel Entered** and **Tunnel Exited**. A **Keyed Cue** with an enemy's template id
  replaces them for that enemy.
- `Entity View Registry > Tunnels`: **Tunnel Enter Vfx** and **Tunnel Exit Vfx** (needs a VFX Pool).

## Project Check messages

All of these are in the **Paths** category. The Map Editor shows the errors of the selected path as well.

| Severity | Message | What to do |
|---|---|---|
| Error | `… continues on another path, but no path is chosen (or it was deleted).` | Choose a **Next Path**, or set the path to leave the level. |
| Error | `… continues on '<path>', which is not a path of this level.` | Choose a path of the same Level Authoring. |
| Error | `… continues on path <n>, but the level has <m> path(s).` | Correct `Next Path` in the Level asset. The first path is 0. |
| Error | `… continues on itself; enemies would never leave it.` | Choose another path. |
| Error | `… is part of a loop (0 > 1 > 0); enemies would never leave the level.` | Let one path of the loop leave the level. |
| Warning | `… walks <x> units over open ground to path <n>.` | The gap of a walk link is wider than 1 unit. Move the two ends together or use a tunnel. |
| Warning | `… enemies stay in the tunnel for <x> s; …` | The tunnel is longer than 30 seconds and the wave seems to have stopped. Shorten it. |

A scene path with a missing or foreign next path still plays: its enemies leave the level at its end. Wrong path numbers, a path that
continues on itself and loops stop the level from baking.

## Scripting

| Member | Meaning |
|---|---|
| `Entity.IsInTunnel` | The enemy is inside a tunnel now. |
| `Entity.PathFollow.TunnelRemaining` | Seconds left inside; 0 outside. |
| `SimEventKind.TunnelEntered` | `EntityId` = enemy, `Position` = entrance, `IntValue` = path it left, `Value` = seconds inside |
| `SimEventKind.TunnelExited` | `EntityId` = enemy, `Position` = exit, `IntValue` = its new path |
| `PathDef.WithFollowingPath(index)`, `PathDef.WithFollowingTunnel(index, seconds)` | Link paths that you build in code |
| `PathDef.FollowingIsTunnel`, `PathDef.TunnelSeconds` | Read the link |

This component shakes a door when an enemy uses it:

```csharp
using TDMaker.Core;
using TDMaker.Unity.View;
using UnityEngine;

public sealed class DoorShake : MonoBehaviour
{
    [SerializeField] private SimulationRunner runner;
    [SerializeField] private Animator door;
    [SerializeField] private int pathIndex;     // path that ends at this door

    private void OnEnable() => runner.EventRaised += OnSimEvent;
    private void OnDisable() => runner.EventRaised -= OnSimEvent;

    private void OnSimEvent(in SimEvent e)
    {
        if (e.Kind == SimEventKind.TunnelEntered && e.IntValue == pathIndex) door.SetTrigger("Shake");
    }
}
```

**In your own systems and modules:**

- `sim.Entities.Enemies` still contains hidden enemies. Skip them with `if (enemy.IsInTunnel) continue;` when you pick targets or
  draw something at their position. `QueryEnemies` and custom target selectors never receive them.
- The built-in timers of a hidden enemy are paused. **Your own timers are not.** If a custom component counts time per enemy, stop
  counting while `IsInTunnel` is true.
- A tunnel of 0 seconds raises both events in the same tick.

## Existing projects

New fields start at **None**, so existing levels, replays and saves are not affected. Adding or changing a link changes the level: a
replay recorded before is refused, and a campaign save slot shows **Content changed since this save** and still plays
([Save compatibility](campaign.md#save-compatibility)). **Content JSON** exports and imports links; files from older versions import
without links.
