# Seat pad

One adjustable upholstered pad for Blender, for chair seats, backs, stools and benches.

![A square seat pad, a round stool pad, a curved back pad and a long bench pad](images/preview.jpg)

- **Any size:** square, round or long, flat or curved
- **Looks stretched over foam:** a gentle swell, a pressed-down middle and small pulls at the corners
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Seat pad.blend`, or append the **Seat pad** object to your scene. Select it and change the settings in its **Seat pad** modifier.
2. **For a ready-made one,** append it from the Hero, Standard or Background file.
3. Replace the placeholder materials: **Cover** and **Underside** go with [Upholstery fabric](https://github.com/StoryUniverseStudio/upholstery-fabric) or [Coated fabric](https://github.com/StoryUniverseStudio/coated-fabric).

The origin is the middle of its underside. The width runs along X. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Width, Depth, Thickness | The size. Thickness is at the edge |
| Corner radius | Seen from above. Half the width makes a round pad |
| Edge radius | How rounded the upper edge is |
| Fullness | How far the middle swells above the edge |
| Bow | Curves it across its width, for backs |
| Puckers | Small pulls in the cover |
| Seed | Different pulls for each number |
| Dip | How far the middle has been pressed down |
| Edge wear, Dirt | Rubbed places, and dust along the lower edge |
| Cover, Underside | The materials |
| Detail | Hero, Standard or Background |

## Ready-made

| Pad | Size |
|---|---|
| Seat pad | 40 × 40 × 3.5 cm |
| Back pad | 39 × 12 × 2.2 cm, curved |
| Stool pad | 34 cm across, 4.5 cm thick |
| Bench pad | 120 × 38 × 5 cm |

Thickness is at the edge. The middle is a little higher.

Names, sizes and origins match in every file, so you can swap one level for another.

## Where the design comes from

It's a common type of padded seat. The sizes are typical ones, not measured from any chair.

## Rebuilding it

From this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The covers in the pictures are [Upholstery fabric](https://github.com/StoryUniverseStudio/upholstery-fabric).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
