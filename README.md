# Making an animation pack

A pack is a folder (or a `.zip` of that folder) with this layout:

```
my_pack/
  pack.json
  icon.png                  (optional, max 256x256: the thumbnail in the pack list)
  animations/
    strike/
      animation.json        (optional)
      frame_001.png
      frame_002.png
      ...
    spare/
      frame_001.png ...
```

## pack.json
```json
{ "format": 1, "name": "Neon Demo", "author": "YourName", "description": "Neon rings for strikes.", "version": "1.0.0" }
```
`name` 2-40 characters (required) · `author` up to 32 · `description` up to 200 · `version` up to 16.

## Frames (the PNG sequence)
Export your animation from any software (Blender, After Effects, Aseprite, Krita, Procreate, Photoshop...) as a
**PNG sequence with transparency**, one folder per animation. Frames play in name order (`frame_2` before `frame_10`).

* every frame in an animation has the same size, between 8x8 and **320x160**
* up to **120 frames** per animation, up to **24 animations** per pack
* at most 16 million pixels in total and an 8 MB zip (needed to share it in the Community)
* the folder name is the animation's name: lowercase letters, digits, `_` and `-`

Tip: the screen is wide (about 2:1). 192x96 or 256x128 looks great. Fewer frames at 12-16 fps is cheaper than many at 30.

## animation.json (all optional)
```json
{
  "fps": 16,
  "loop": true,
  "duration": 90,
  "label": true,
  "weight": 1,
  "priority": 0,
  "when": {
    "events": ["strike", "turkey"],
    "pins_knocked": { "min": 0, "max": 10 },
    "pins_left":    { "min": 0, "max": 10 },
    "ball":         { "min": 1, "max": 3 }
  }
}
```
| key | meaning | default |
|---|---|---|
| `fps` | frames per second (1-60) | 12 |
| `loop` | repeat, or hold the last frame | true |
| `duration` | how long it shows, in ticks (20 = 1 s) | 90 |
| `label` | also draw the text label (STRIKE! etc.) | true |
| `weight` | chance when several animations match equally (1-10) | 1 |
| `priority` | higher beats lower among matching animations | 0 |
| `when.events` | `none gutter split spare strike turkey perfect`; leave out for "any roll" | any |
| `pins_knocked` / `pins_left` / `ball` | only when the roll is in this range | any |

These are the same rules as the base mod's own animations (see its ANIMATIONS.md), so a pack can be as specific
or as general as you like. If your pack has nothing for a roll, the player's *Fallback to default* switch decides
whether the default animation plays.

## Install it

Install: open **Animation Packs** (default key **K**, or the button above the Bowling Terminal), then drag the `.zip` onto the window. Share it from the *Downloaded* tab with **Upload**.

Any uploaded packs will take time to be manually approved to be uploaded to the community tab. Please have patcience as I am very busy. Be sure to check back onmce or twice a day to see if yours has been approved.
