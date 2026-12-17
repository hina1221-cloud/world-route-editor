# World Route Editor

**Sketch a world. Generate its maps. Walk the routes before you build the game.**

[Buy and download World Route Editor on itch.io](https://hina1221.itch.io/world-route-editor)

World Route Editor is a lightweight game map editor for building connected villages, forests, coastlines, and other game areas. Use the offline visual editor to plan routes, or use the included Codex Skill to generate from a prompt or saved route plan.

## From route layout to actual game maps

The built-in example starts in **Harbor Village**. Its east exit leads to **Northern Pine Forest**. Its south exit leads to **Stormy Hill**, with a cave in the snow. The preview below shows the three actual PNG exports arranged together; the arrows show how they connect. The tool exports one map PNG per area, plus connected world data.

![Actual generated map PNGs: Harbor Village, Northern Pine Forest, and Stormy Hill](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDExNTcyMy5wbmc=/original/75fIgS.png)

## Quick start in the browser

1. **Lay out the world.** Click empty space to add an area. Drag an area to reposition it, drag its corner to resize it, or use its menu to choose a village or terrain. Select **Load Example** to follow along.

   ![Drag a region to resize it in the editor](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDExNTM5OC5naWY=/original/kg9vkD.gif)

2. **Connect exits and add caves.** Click an exit and then the next area’s entrance. Use **Cave Markers** to place a cave.

   ![Connect exits between regions and place a cave](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDExNTM5OS5naWY=/original/qzuk5y.gif)

3. **Generate and walk-test.** Select **Generate World** and move with the arrow keys or on-screen controls to check how the routes connect.
4. **Save and export.** Save Route JSON to reopen your layout, export World JSON for connected map data, or save the selected area as a PNG.

## Generate from a prompt in Codex

After installing the included Skill, ask:

> Generate a village with two walkable paths: one to a snowy forest and one to a swamp. Add a cave to the forest. Export a PNG for each map and export World JSON.

Or give Codex your saved Route JSON to reuse the same layout.

## What’s in the download

The offline browser editor, the installable Codex Skill, a sample route, a quick-start README, and an illustrated English guide. The editor works in a modern browser without Codex or Node.js; it defaults to English and also offers Traditional Chinese. The optional Skill requires Codex desktop or CLI and Node.js 18 or later.

This repository is the public guide. [The full installation package is sold on itch.io](https://hina1221.itch.io/world-route-editor).


## Updates

Major version updates will be announced separately.
