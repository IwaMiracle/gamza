# PODYEZD PSX: Free Post-Soviet Stairwell Kit

A modular apartment-block stairwell in the style of PS1-era horror games. Ten pieces, one texture atlas, and a walkable three-storey demo scene.

## What's inside

| Model | Triangles | Notes |
| --- | ---: | --- |
| POD_Wall | 80 | Green paint below, whitewash above. 3 × 2.8 m |
| POD_StairFlight | 182 | 8 risers, 1.4 m wide, 3 m long, rises 1.4 m, with railing |
| POD_Landing | 80 | Tiled slab, 3 × 1.5 m, 0.2 m thick |
| POD_WindowRadiator | 322 | Wall module with window, sill, radiator and riser pipe |
| POD_ApartmentDoor | 228 | Wall module with padded leatherette door, number plate, bell |
| POD_ElevatorDoors | 186 | Wall module with lift doors, call button and floor indicator |
| POD_Mailboxes | 320 | Block of 15 boxes, one forced open |
| POD_ElectricPanel | 184 | Wall cabinet with conduits running floor to ceiling |
| POD_CageLamp | 482 | Wall-mounted bulkhead lamp in a wire cage |
| POD_AshCan | 208 | Rusty tin can full of cigarette butts |
| **Total** | **2272** | |

```
models/fbx/      one FBX per piece, texture embedded
models/glb/      one GLB per piece, texture embedded, nearest filtering set
textures/        podyezd_atlas.png, 1024 × 1024, albedo only
blend/           podyezd_kit.blend, with Kit and Demo collections, texture packed
demo_unity/      PodyezdDemo.unitypackage
previews/        renders of the kit and the demo
LICENSE.txt      what you can and can't do with the kit
```

## Texture settings

Use **point / nearest filtering** with **no mipmaps** and no compression. All dirt and stains are painted into the albedo; there are no normal or roughness maps. FBX has no field for filtering, so set it in your engine. GLB already carries it.

## Snapping

Scale is 1 unit = 1 metre. Snap on a **3 × 2.8 m grid**, or 1.5 m for landings.

- The origin of every piece is at **floor level, at the left end of the piece**.
- In Blender, wall pieces run along +X and their visible face looks toward -Y. In Unity they run along -X and face +Z.
- Wall-mounted props (mailboxes, panel, lamp) hang at their real height above their origin. Put a prop's origin on the base line of a wall, slide it sideways, and it sits correctly.
- A flight rotated 180° makes the return flight, with the railing on the stairwell side.
- `POD_Landing` has its walking surface at Z = 0, with the slab below it.

## Unity demo

Import `demo_unity/PodyezdDemo.unitypackage`, then open `Assets/PODYEZD_PSX/Scenes/PodyezdDemo.unity` and press Play. WASD and mouse to walk.

Built in Unity 6000.0 with the Built-in Render Pipeline. The prefabs already have mesh colliders, except the lamp and the can.

**If the walker throws an input error:** the demo uses the legacy Input Manager. Go to Edit > Project Settings > Player > Other Settings and set **Active Input Handling** to **Both**.

**On URP:** select the two materials in `Materials/` and change their shaders by hand. Set `M_Podyezd` to `Universal Render Pipeline/Lit` and `M_Podyezd_LampUnlit` to `Universal Render Pipeline/Unlit`, then assign `podyezd_atlas` as the Base Map on both.

## License

Free for personal and commercial projects. You can modify the models. You can't resell or redistribute them, on their own or in another asset pack. Credit is appreciated but not required. Full terms are in `LICENSE.txt`.

## More like this

A larger kit in the same style and on the same grid is planned: **PANELKA PSX**, with apartments, a basement, a roof, a courtyard and garages. Follow https://endivmi.itch.io/podyezd-psx to hear when it's out.

## Content note

All signs, numbers and graffiti are fictional. The kit contains no real brands and no Soviet state symbols.
