# The Admin Compass

The Admin Compass is how you manage regions without typing anything. Right click it and a book opens. The left page lists the regions you are allowed to see, and the right page shows the one you picked.

![The Admin Compass book](images/admin-panel.png)

## Getting one

Craft it from a map, a compass and a stick, stacked vertically with the map on top.

```
   M
   C
   S
```

It is also in the Location Tooltip creative tab.

Anyone can craft one and anyone can open it. What you see inside depends on who you are, which is the next section.

## What you see in it

**If you are an admin**, every region within range, whoever made it.

**If you are a normal player**, only the regions you own. If you have not made any, the list is empty, and that is normal rather than broken.

There is one extra thing a normal player can see, which is a village they are standing in when the server has player naming switched on. Pick it and a **Name it** button appears under the book. See [Villages and Structures](Villages-and-Structures).

## Reading the pages

Each line on the left page has a map icon, the name and how far away the region is. Villages get a house, other structures get a marker, and regions people made get a coloured banner. On 1.20.1, which has no house icons, villages get a brown banner. Regions in another dimension show the dimension instead of a distance.

The nearest regions come first. Turn the page with the arrows at the bottom or the scroll wheel.

Click a line and the right page shows what it is, which dimension it is in, its shape on a small map, its size, its centre and, for regions people made, the owner. The white dot on the map is you.

Under **Protections** are the flags that region has set. A green tick means allowed and a red cross means denied. Flags left on Inherit are not shown, so **None set** means the region has no opinions of its own.

## Searching

The box at the top of the left page filters the list as you type. It matches on the name, so if you have three hundred shops and you want Bob's, type Bob.

## Editing

Pick a region and press **Edit** under the book. You get the same book you saw when you created the region. Change the name, click the protection icons, save.

![Editing a region](images/edit-region.png)

Two things worth knowing.

Renaming a region that was made automatically for a structure converts it to a normal region. It stops being managed by the automatic tagger and nothing will rename it later. This is how you claim a village or a fortress properly.

Saving writes whatever the icons currently show. If you open a region, change the name and save, the flags are written as they appear on screen, so do not go clearing things you meant to keep.

## Deleting

Pick a region and press **Delete**. The button changes to **Really delete?** for a few seconds, and pressing it again deletes the region.

Deleting does not touch the world. Blocks stay where they are, and any regions nested inside carry on working. All that changes is that the name and protections from that region stop applying.

## The list refreshes itself

The book asks the server for a fresh list every few seconds while it is open. So if you walk into a village with the book open, the village appears on its own without you closing and reopening it.

## The needle

The compass needle points the way a compass normally does. It is cosmetic, and it works the same on every supported version.
