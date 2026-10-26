# The HUD

The pills are the bits that sit on your screen. There are five of them, they all work the same way, and you place them by dragging.

![Pills sharing the top centre anchor, lined up in a row](images/hud-overview.png)

## The five pills

**Region.** The name of wherever you are standing. Out in the open it reads Wilderness, or The Nether and The End if you are in those. On by default.

**Clock.** The in game time. On by default. Turn on 24 hour time if you would rather see 14:30 than 2:30 PM.

**Coordinates.** Your X, Y and Z. On by default.

**Biome.** The biome you are standing in, using the game's own name for it, so it gets translated properly if you play in another language. On by default.

**FPS.** Your frame rate. Off by default.

Turn any of them on or off on the left page of the settings book.

## Moving them

Open your mod list, find Location Tooltip, hit Settings and press **Move pills** under the book.

The world dims, your pills stay exactly where they are with an outline around each one, and you drag them wherever you want. Drop a pill and it stays there. That is the whole thing.

![Dragging the clock pill into the top left zone](images/move-pills.png)

A few things make it easier to be precise.

**Zones show where it will stick.** While you drag, faint lines split the screen into six zones and the one your pill is in lights up, with a label like *Top left*. The pill stays attached to that part of the screen if the window changes size.

**It snaps to edges.** Bring a pill within a few pixels of a screen edge and it goes flush, with a line along that edge to show it caught.

**It snaps to the middle.** Same again for the centre of the screen, either horizontally or vertically, with a line down or across the middle.

**Pills line up when you stack them.** Drop a pill on top of another and the two join into a row, evenly spaced. The row you are about to join lights up before you let go, and the label tells you what will happen, something like *joins Region and Clock*.

**Rows move together.** Any row of two or more pills gets a box around it. Grab that box, rather than a pill inside it, and the whole row moves as one. Grab a single pill and you pull just that one out of the row.

**Nothing can go off screen.** Pills are clamped to the window, so you cannot lose one off an edge.

**Reset** puts all five back in a row at the top centre.

The order within a row is fixed: region, then clock, then coordinates, then FPS, then biome.

## Making them look different

Everything about how the pills look is on the right page of the settings book: size, gap, padding, height, opacity, corners, border and text shadow. Every setting applies as you drag the slider, and the book sits low on the screen so you can watch your pills change while you adjust them.

Full list in [Configuration](Configuration).

## Turning it off entirely

Switch all five pills off and the mod draws nothing at all. That is a reasonable thing to want on a server where you only care about the region protections.

## Boss bars

If a boss bar is on screen, pills at the top centre get out of the way on their own. You do not need to configure anything.
