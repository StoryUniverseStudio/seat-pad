# Seat pad: notes for AI agents

One adjustable upholstered pad for Blender, for chair seats, backs, stools and benches. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Seat pad.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Seat pad.blend", link=False) as (src, dst):
    dst.objects = ["Seat pad"]
pad = dst.objects[0]
bpy.context.scene.collection.objects.link(pad)

modifier = pad.modifiers["Seat pad"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Width"]).value = 0.45
getattr(modifier.properties.inputs, ids["Thickness"]).value = 0.05
pad.update_tag()
```

## What to rely on

- **Origin:** the middle of the underside. Width runs along X and depth along Y.
- **Bow** moves the middle towards +Z. Use a negative one for a chair back that curves away from you.
- **Material slots:** `Cover`, `Underside`. **UVs:** `UVMap`, in metres. **Attributes:** `wear` and `cavity`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The sides bulge by about a millimetre** each way beyond Width and Depth.
- **It has no piping, buttons or staples.**
- **Background has no puckers.**

## Change it

The script is `seat-pad/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render a corner and the whole top in low light, at all three detail levels.
