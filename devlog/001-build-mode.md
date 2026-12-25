# 001: Build Mode

*December 2026*

<p align="center">
  <img src="../assets/devlog-001/hero.gif" alt="A castle going up piece by piece" width="100%">
</p>

The first system of OP I can show is the one you build with. Everything stands on a grid, everything can be undone, and a building can have floors above the ground and floors below it. Built in C++ in Unreal Engine 5.

The castle above is made of the same walls, floors, doors and windows as everything else here. The clip plays the finished castle back piece by piece.

## Walls first

<img src="../assets/devlog-001/walls.gif" alt="Drawing four walls until they close a room" width="100%">

Click, pull, click. When the last wall closes the loop it becomes a room, and the walls in front of the camera step out of the way.

## Doors and windows

<img src="../assets/devlog-001/doors.gif" alt="Sliding a door and windows along a wall" width="100%">

Doors and windows slide along the wall and cut their own opening. Take one out and the wall is whole again.

## One build, many finishes

<img src="../assets/devlog-001/paint.gif" alt="A tiled floor and a stone wall changing their finish" width="100%">

Hold Shift and the whole room shows the new finish. Click to keep it, let go to leave it as it was.

## Changing your mind

<img src="../assets/devlog-001/move.gif" alt="Lifting a room, turning it and placing it" width="100%">

A room lifts as one piece, with its doors and windows in it.

<img src="../assets/devlog-001/undo.gif" alt="Undoing a room to an empty lot and redoing it" width="100%">

One action is one undo step, however many pieces it touched.

## Up and down

<img src="../assets/devlog-001/basement.gif" alt="Placing stairs that open the ground" width="100%">

Stairs open the floor above them. Under the ground they open the ground itself.

<img src="../assets/devlog-001/levels.gif" alt="The castle from the dungeon to the roofs" width="100%">

## Seeing inside

<img src="../assets/devlog-001/view.gif" alt="Walls up, cut away and down" width="100%">

Three views: walls up, cut away, and down.

| The gate | The keep | The dungeon |
|---|---|---|
| <img src="../assets/devlog-001/castle-gate.jpg" alt="The gate of the castle" width="100%"> | <img src="../assets/devlog-001/castle-keep.jpg" alt="The keep and the wall walks" width="100%"> | <img src="../assets/devlog-001/castle-dungeon.jpg" alt="The dungeon under the courtyard, in build mode" width="100%"> |

## What it can do so far

**Placing**

| Action | How it works |
|---|---|
| Draw walls and fences | Click, pull, click. Pieces sit on grid edges, 50 cm each. The line is checked as a whole and placed only if all of it fits |
| Replace walls | Draw over an existing line. The pieces change type and the doors in them stay |
| Doors, windows, gates | They snap along the wall in small steps. The wall is split into slices around the opening |
| Floors | Drag a rectangle. Every cell is its own piece |
| Stairs | They open the floor above and keep both ends clear |
| Basements | Stairs into the ground open it and line the hole. The lining takes any wall finish |
| Furniture | Finer grid than the walls. Near a wall it turns its back to it. A piece that would block a door or cut off a room can't be placed |
| Preview | Shows the real piece with a light tint: blue fits, red doesn't, and the panel says why |

**Editing**

| Action | How it works |
|---|---|
| Select | Click for one piece, Shift to add more, double click for a whole side of a room, drag for a rectangle |
| Move | The selection leaves the grid while it is carried, so it never blocks itself. Cancel puts it back |
| Move a side of a room | The walls next to it grow or shrink with it, and the room stays closed |
| Copy | The copy stays in hand after each placement until it is cancelled |
| Turn | In steps of 90 degrees, around the middle of the selection. Doors go through the ways they can open |
| Delete | One piece, a rectangle, or along a line while drawing. Everything that would go is outlined in red first |
| Pick | Takes the type of a placed piece into the hand |
| Paint | Each side of a wall has its own finish. Holding Shift previews the walls or the floor of the whole room, a click applies it |
| Undo and redo | Each step stores the pieces it changed, before and after |

**Handled by the system**

| What | How it works |
|---|---|
| Rooms | A flood fill from outside the lot finds the closed areas each time a wall changes |
| Corners | Columns appear where walls meet and take the finish of the wall next to them |
| Support | Upper floors need a room below. If an action would leave something in the air, the game asks first |
| Door swing | The space a door needs to open is kept free. In a corner the hinge goes to the corner side |
| Views | Walls up, cut away or down, one floor at a time, and a top-down camera |
| Catalog | Categories, search and a page of finishes for each item |
| Saving | The house is written to a JSON file after each change |

## Under the hood

- The house is a list of placed pieces. Everything you see is built from that list.
- Each kind of piece has its own placement rules, and the preview uses the same ones as the click.
- New walls, doors and floors come from data tables.
- Pieces with the same mesh are drawn together as instances.

## Next

L-shaped and U-shaped stairs, railings, roofs.

---

<sub>Images and clips are for viewing only. All rights reserved.</sub>
