# World Route Editor

[Get 1.2.0 RC2 on itch.io](https://hina1221.itch.io/world-route-editor) · [繁中圖解](https://shuwei-tv.com/works/routes/)

## 1.2.0 RC2 · Cliffs, ramps and stairs

Extract the ZIP and open world-route-editor/assets/World-Route-Editor.html in a desktop browser. The main canvas supports Traditional Chinese and English. The new elevation tools are labeled in Traditional Chinese.

Choose 岩谷示範 (ravine demo) and 試走 (walk). A and B are one cell apart. Follow the white dots on a 15-step detour via the left ramp. Brown faces mark cliffs, stripes mark stairs and red marks a blocked shot.

Select a connected map and open 岩壁與高程. Paint levels 0–7 with 高度筆. Differences in height create cliffs. Click a cell edge with 岩壁 to block movement and attacks both ways on level ground too. Use 坡道 (ramp) or 石階 (stairs) between walkable cells one level apart. Add stairs between A and B to shorten the walk to one step.

Swap A and B. The editor blocks melee, arrows and magic across walls or between levels, even on a connector. This simulation is separate from Dawnrealm. The Godot blockout uses physical walls and flat markers for connectors, without 3D stair or slope meshes.

Apply your changes. Save and reopen Route JSON for editing. Older routes start at level 0. Generate World and export World JSON for collision data or PNG for a preview. RC2 improves PNG download timing after another export.

## 岩壁與高程｜操作指南

解壓縮後用桌面瀏覽器開啟 World-Route-Editor.html，按「岩谷示範」再按「試走」。白點是路徑，棕色岩面是岩壁，箭頭指向上坡，橫紋是石階，紅線表示射線受阻。

選取已連到起點的地圖，按「岩壁與高程」，用高度筆畫 0–7 層。高差自動形成岩壁，同層也能點兩格交界畫牆，雙向阻擋移動和攻擊。坡道與石階只能連接相差一層的可走格。試著在 A、B 之間加石階，繞路 15 步就縮短成 1 步。

對調 A、B 測試近戰、箭矢和魔法。隔牆或跨層都會受阻，坡階可走也一樣。這是工具內模擬，尚未接入《曙境》主遊戲。Godot 白模保留實體牆，坡階用平面標記，沒有自動產生真正的 3D 斜坡。

套用後儲存 Route JSON，再用「開啟路線檔」讀回。舊檔沒有高程時是第 0 層。生成世界後下載 World JSON 取得碰撞資料，或下載 PNG 預覽。RC2 已改善連續匯出時 PNG 延遲的問題。

File · `World-Route-Editor-Codex-1.2.0-rc2.zip`

SHA-256 `ff0f84b0c3d83ece88fe32269edcd76d799177090e6ea965dbf9cf1267f99e1a`

## One route, three ways to build

Build a village on the 5×5 cards, link the exits, and follow an S-shaped woodland trail to a cave marker. Keep the same editable Route JSON through all three workflows.

1. **Lightweight web / 2D:** keep the original generator and exports. Reuse tiles in your game for a smaller download; preview PNGs are not a tileset.
2. **Polished 2D:** export the selected map and exact anchors to guide GPT art. Match the connected regions without changing playability. Large painted backgrounds can use more memory than reusable tiles.
3. **Godot 4 3D:** use world data for the walkable layout and the AI concept as art direction. The included demo has been walked from village to cave marker and back. It is a 3D blockout, not automatic image-to-3D, finished art, or a cave interior.

![Painted 2D concept of the sample village, S-shaped trail and cave](https://img.itch.zone/aW1hZ2UvNTY0MDY4OS8zNDM5MjQ0OC5wbmc=/original/zWy%2F4W.png)

[Get the complete 1.2.0 RC2 package on itch.io](https://hina1221.itch.io/world-route-editor). This GitHub repository is the public guide.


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

The offline browser editor, the installable Codex Skill, a sample route, a quick-start README, and an illustrated English guide. The editor works in a modern browser without Codex or Node.js; it defaults to Traditional Chinese and the main canvas also offers English. The optional Skill requires Codex desktop or CLI and Node.js 18 or later.

This repository is the public guide. [The full installation package is sold on itch.io](https://hina1221.itch.io/world-route-editor).


## Updates

Major version updates will be announced separately.
