# Configuration

Almost everything you might want to change has a screen. Open your mod list, find Location Tooltip and hit Settings, and you get a small menu with two ways in.

**Move the pills** opens the editor, where you drag the pills around. That covers everything about where things sit, so there are no position numbers to type any more. See [The HUD](The-HUD).

**Appearance** covers which pills show and how they look.

You do not need Cloth Config for any of this. The mod draws its own screens. Cloth Config is still listed as an optional dependency so nothing breaks if you have it, but it is no longer used.

## What is on the Appearance screen

### Which pills show

Region name, Clock, 24 hour time, Coordinates, Biome and FPS. Region, clock, coordinates and biome are on by default. FPS is off.

### Size

**Size** is the one that matters. It scales the text and the icons together, so bigger just means bigger. Runs from 0.5 to 2.5.

**Gap between pills** is the space between pills that share a spot, from 0 to 48.

### Fine tuning

Two knobs you probably will not need.

**Padding** is the space between the text and the pill edge, 0 to 24.

**Height** stretches or squashes the pill without changing the text size, 0.5 to 2.5.

### Look

**Background** is how solid the pill is behind the text, 0 to 1. At 0 you get floating text with no pill at all.

**Corner rounding** from 0 to 16. At 0 the corners are square. At 1 you get a single pixel clipped off each corner. Higher values round them properly. It caps at half the pill height, so very large values stop making a difference.

**Border width** from 0 to 4, drawn as a ring around the outside of the pill.

**Text shadow** on or off.

## The config file

`config/locationtooltip.json`, one per player. You should not need to open it, but it is plain JSON if you want to.

| Setting | Default | What it is |
|---|---|---|
| `showRegionName` | `true` | The region name pill. |
| `showClock` | `true` | The clock pill. |
| `time24h` | `false` | 14:30 instead of 2:30 PM. |
| `showCoords` | `true` | The coordinates pill. |
| `showBiome` | `true` | The biome pill. |
| `showFps` | `false` | The FPS pill. |
| `pillScale` | `1.0` | Master size for text and icons. |
| `pillPadding` | `2` | Space between text and pill edge. |
| `pillHeightScale` | `1.0` | Pill height without changing text size. |
| `spacing` | `5` | Gap between pills sharing a spot. |
| `backgroundOpacity` | `0.25` | How solid the pill background is. |
| `cornerRadius` | `1` | Corner rounding. |
| `borderWidth` | `0` | Outline around the pill. |
| `shadow` | `true` | Drop shadow on the text. |
| `configVersion` | | Used to upgrade old config files. Leave it alone. |

Each pill also stores where it sits, as an anchor plus two offsets: `position` with `xOffset` and `yOffset` for the region pill, then `clockPosition`, `coordsPosition`, `biomePosition` and `fpsPosition` with their own offsets. The editor writes all of these for you and is much easier than working them out by hand.

Anchors are `TOP_LEFT`, `TOP_CENTER`, `TOP_RIGHT`, `BOTTOM_LEFT`, `BOTTOM_CENTER` and `BOTTOM_RIGHT`.

## Server settings

`config/locationtooltip-structures.json` lives with the server and applies to everybody. In single player your own game is the server, so it is in the same folder.

Everything here can be set with commands instead, which is easier because it takes effect immediately. See [Commands](Commands).

| Setting | Default | What it does |
|---|---|---|
| `enabled` | `true` | Automatic structure tagging as a whole. |
| `tagModdedStructures` | `true` | Whether structures from other mods get tagged. |
| `nameVillages` | `true` | Whether villages get a generated place name. |
| `allowPlayerVillageNaming` | `false` | Whether players can name villages they are standing in. |
| `structures` | a list | Vanilla structure ids that get tagged. |
| `denied` | empty | Ids excluded even if they would otherwise be tagged. |

`denied` wins over `structures`.

## Region data

`<world>/locationtooltip/regions/<namespace>/<dimension>.json`, one file per dimension, in readable JSON. Copy the folder to back your regions up. It is written as soon as anything changes.

## Upgrading from an older version

Config files carry a `configVersion` and are upgraded automatically the first time a newer version loads them. Your pills keep the size and position they had. If you had the old separate text scale and icon size, they are folded into the single Size setting.
