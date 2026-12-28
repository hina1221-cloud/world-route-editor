# World Route Editor

English · [繁體中文](README.zh-TW.md) · [Get 1.2.0 RC2 on itch.io](https://hina1221.itch.io/world-route-editor)

## 1.2.0 RC2 · Cliffs, ramps and stairs

Two tiles touch, yet walking between them takes 15 steps. Add a staircase and the trip takes one. Use this offline map editor to connect areas, shape cliffs and test what a player can reach or hit.

## Quick start

Choose **World-Route-Editor-Codex-1.2.0-rc2.zip** in the download list. Extract it into a new folder. Open **world-route-editor → assets → World-Route-Editor.html** in a modern desktop browser. No installation needed. The main canvas starts in Traditional Chinese and offers English. The elevation panel currently uses Traditional Chinese. This guide gives its controls in English.

### 1. Walk around the cliff

Choose **Ravine demo** and **Walk**. Follow the white dots from A around the brown cliff to the ramp on the left. The triangle points uphill. The red line shows a blocked attack.

![RC2 ravine. The left ramp puts B 15 steps from A.](https://shuwei-tv.com/works/routes/rc2-15.png)

### 2. Open a shortcut

Select **Stairs** and click the border between A and B. Look for the striped steps. Walk again. The route now takes one step.

![RC2 shortcut. Stairs connect A and B in one step.](https://shuwei-tv.com/works/routes/rc2-1.png)

### 3. Try an attack in both directions

Test melee, arrows and magic. Even with stairs, attacks cannot cross levels. Use **Swap** to reverse A and B, then **Undo** to compare routes. These rules run inside the editor only. Dawnrealm has no live integration yet.

## Build your own route

Click empty canvas space to add a map. Link exits on different cards to form a route from the start. Select a connected card and open **Cliffs and elevation**.

**Paint height.** Choose a level from 0–7 and drag with Height brush. Each tile has one level. Use the separate ground brush for surface details.

**Block or connect.** A height change creates a cliff. On level ground, click an edge with Wall to block movement and attacks both ways. Place Ramp or Stairs between walkable tiles exactly one level apart. For a two-level climb, add a landing.

## Save, reopen and export

Choose Apply to route or Use demo route. Choose **Save Route JSON** to keep editing later. Use **Open Route JSON** to reload it. Older files without elevation start at level 0. Keep a copy before editing.

Choose **Generate World** and walk with the arrow keys. **Export World JSON** saves gates and collision data. **Export Current Area PNG** saves a preview of one area. RC2 improves PNG download timing after a JSON export.

Cave entrances are markers. The Godot blockout includes wall collision and flat ramp and stair markers. It does not build 3D slopes.

File · `World-Route-Editor-Codex-1.2.0-rc2.zip`

SHA-256 `ff0f84b0c3d83ece88fe32269edcd76d799177090e6ea965dbf9cf1267f99e1a`

## Generate from a prompt in Codex

After installing the included Skill, ask:

> Generate a village with two walkable paths: one to a snowy forest and one to a swamp. Add a cave to the forest. Export a PNG for each map and export World JSON.

Or give Codex your saved Route JSON to reuse the same layout.

## What’s in the download

The offline browser editor, the installable Codex Skill, a sample route, a quick-start README, and an illustrated English guide. The editor works in a modern browser without Codex or Node.js. It defaults to Traditional Chinese and the main canvas also offers English. The optional Skill requires Codex desktop or CLI and Node.js 18 or later.

This repository is the public guide. [The full installation package is sold on itch.io](https://hina1221.itch.io/world-route-editor).


## Updates

Major version updates will be announced separately.

## Archive · Earlier workflows and v1.0.8 examples

These examples show earlier controls and cave behavior. For the current release, follow the RC2 guide above.

<details>
<summary>View legacy examples</summary>

### One route, three ways to build

Build a village on the 5×5 cards, link the exits, and follow an S-shaped woodland trail to a cave marker. Keep the same editable Route JSON through all three workflows.

1. **Lightweight web / 2D:** keep the original generator and exports. Reuse tiles in your game for a smaller download; preview PNGs are not a tileset.
2. **Polished 2D:** export the selected map and exact anchors to guide GPT art. Match the connected regions without changing playability. Large painted backgrounds can use more memory than reusable tiles.
3. **Godot 4 3D:** use world data for the walkable layout and the AI concept as art direction. The included demo has been walked from village to cave marker and back. It is a 3D blockout, not automatic image-to-3D, finished art, or a cave interior.

![Painted 2D concept of the sample village, S-shaped trail and cave](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDM5MjQ0OC5wbmc=/original/zWy%2F4W.png)

[Get the complete 1.2.0 RC2 package on itch.io](https://hina1221.itch.io/world-route-editor). This GitHub repository is the public guide.


**Sketch a world. Generate its maps. Walk the routes before you build the game.**

[Buy and download World Route Editor on itch.io](https://hina1221.itch.io/world-route-editor)

World Route Editor is a lightweight game map editor for building connected villages, forests, coastlines, and other game areas. Use the offline visual editor to plan routes, or use the included Codex Skill to generate from a prompt or saved route plan.

### From route layout to actual game maps

The built-in example starts in **Harbor Village**. Its east exit leads to **Northern Pine Forest**. Its south exit leads to **Stormy Hill**, with a cave in the snow. The preview below shows the three actual PNG exports arranged together; the arrows show how they connect. The tool exports one map PNG per area, plus connected world data.

![Actual generated map PNGs: Harbor Village, Northern Pine Forest, and Stormy Hill](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDExNTcyMy5wbmc=/original/75fIgS.png)

### Quick start in the browser · v1.0.8

1. **Build on a 5 × 5 grid.** Add a map by clicking open space. Drag a card’s center to move it. Drag its lower-right handle to make a flat wide map, a tall map, or a square. The generated terrain follows the card’s proportions.
2. **Connect roads.** Click one of the 16 outer cells on the first card, then an outer cell on a second card. Each outer cell is a distinct connection point.
3. **Draw an S or a loop.** Click the pencil on a map card and sketch an S-curve or one continuous closed circle. Click **Save guide**, then **Generate World** to see the resulting walkable corridor or loop. The guide shapes the terrain without painting your sketch onto the map. Keep the circle well clear of the edge for a clean loop.
4. **Connect two cave entrances.** Add a second card with **Cave** terrain. Open **Cave Markers**, choose **Place Caves**, and place one mouth in any of the 25 cells on each card. Click the two cave icons in order, or drag one onto the other. Generate the world, enter the cave, and return through the paired mouth. You can add other cave pairs for more passages or underground levels.
5. **Test and save.** Walk with the arrow keys or on-screen arrows. Use **Save Route JSON** to keep the editable plan and **Load Route JSON** to reopen it. Export **World JSON** for connected map data or save an individual map as a **PNG**.

### Real v1.0.8 demonstrations

#### 1. S-shaped route

![S-shaped sketch on the 5 × 5 grid and its generated route](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDE2MzMxOC5wbmc=/original/6pUOAo.png)

#### 2. Circular route

![Closed circle sketch and the generated walkable loop](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDE2MzMxNy5wbmc=/original/XN16J6.png)

#### 3. Paired caves and an underground map

![Place two cave mouths, connect them, and enter the underground map](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDE2MzMxOS5wbmc=/original/GBRxpC.png)

#### 4. Resize to wide, tall, or square

![Quick demo of dragging the lower-right handle](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDE2MzM1MS5naWY=/original/zrUjdv.gif)


</details>
