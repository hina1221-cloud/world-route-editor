# World Route Editor

## Version 1.1.3: one route, three ways to build

Build a village on the 5×5 cards, link the exits, and follow an S-shaped woodland trail to a cave marker. Keep the same editable Route JSON through all three workflows.

1. **Lightweight web / 2D:** keep the original generator and exports. Reuse tiles in your game for a smaller download; preview PNGs are not a tileset.
2. **Polished 2D:** export the selected map and exact anchors to guide GPT art. Match the connected regions without changing playability. Large painted backgrounds can use more memory than reusable tiles.
3. **Godot 4 3D:** use world data for the walkable layout and the AI concept as art direction. The included demo has been walked from village to cave marker and back. It is a 3D blockout, not automatic image-to-3D, finished art, or a cave interior.

![Painted 2D concept of the sample village, S-shaped trail and cave](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDM5MjQ0OC5wbmc=/original/zWy%2F4W.png)

[Get the complete v1.1.3 package on itch.io](https://hina1221.itch.io/world-route-editor). This GitHub repository is the public guide.


**Sketch a world. Generate its maps. Walk the routes before you build the game.**

[Buy and download World Route Editor on itch.io](https://hina1221.itch.io/world-route-editor)

World Route Editor is a lightweight game map editor for building connected villages, forests, coastlines, and other game areas. Use the offline visual editor to plan routes, or use the included Codex Skill to generate from a prompt or saved route plan.

## From route layout to actual game maps

The built-in example starts in **Harbor Village**. Its east exit leads to **Northern Pine Forest**. Its south exit leads to **Stormy Hill**, with a cave in the snow. The preview below shows the three actual PNG exports arranged together; the arrows show how they connect. The tool exports one map PNG per area, plus connected world data.

![Actual generated map PNGs: Harbor Village, Northern Pine Forest, and Stormy Hill](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDExNTcyMy5wbmc=/original/75fIgS.png)

## Quick start in the browser · v1.0.8

1. **Build on a 5 × 5 grid.** Add a map by clicking open space. Drag a card’s center to move it. Drag its lower-right handle to make a flat wide map, a tall map, or a square. The generated terrain follows the card’s proportions.
2. **Connect roads.** Click one of the 16 outer cells on the first card, then an outer cell on a second card. Each outer cell is a distinct connection point.
3. **Draw an S or a loop.** Click the pencil on a map card and sketch an S-curve or one continuous closed circle. Click **Save guide**, then **Generate World** to see the resulting walkable corridor or loop. The guide shapes the terrain without painting your sketch onto the map. Keep the circle well clear of the edge for a clean loop.
4. **Connect two cave entrances.** Add a second card with **Cave** terrain. Open **Cave Markers**, choose **Place Caves**, and place one mouth in any of the 25 cells on each card. Click the two cave icons in order, or drag one onto the other. Generate the world, enter the cave, and return through the paired mouth. You can add other cave pairs for more passages or underground levels.
5. **Test and save.** Walk with the arrow keys or on-screen arrows. Use **Save Route JSON** to keep the editable plan and **Load Route JSON** to reopen it. Export **World JSON** for connected map data or save an individual map as a **PNG**.

## Real v1.0.8 demonstrations

### 1. S-shaped route

![S-shaped sketch on the 5 × 5 grid and its generated route](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDE2MzMxOC5wbmc=/original/6pUOAo.png)

### 2. Circular route

![Closed circle sketch and the generated walkable loop](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDE2MzMxNy5wbmc=/original/XN16J6.png)

### 3. Paired caves and an underground map

![Place two cave mouths, connect them, and enter the underground map](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDE2MzMxOS5wbmc=/original/GBRxpC.png)

### 4. Resize to wide, tall, or square

![Quick demo of dragging the lower-right handle](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDE2MzM1MS5naWY=/original/zrUjdv.gif)

## Generate from a prompt in Codex

After installing the included Skill, ask:

> Generate a village with two walkable paths: one to a snowy forest and one to a swamp. Add a cave to the forest. Export a PNG for each map and export World JSON.

Or give Codex your saved Route JSON to reuse the same layout.

## What’s in the download

The offline browser editor, the installable Codex Skill, a sample route, a quick-start README, and an illustrated English guide. The editor works in a modern browser without Codex or Node.js; it defaults to English and also offers Traditional Chinese. The optional Skill requires Codex desktop or CLI and Node.js 18 or later.

This repository is the public guide. [The full installation package is sold on itch.io](https://hina1221.itch.io/world-route-editor).


## Updates

Major version updates will be announced separately.
