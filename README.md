# AI 世界概念圖 → 32×32 格切片 → 無縫可走世界

## AI world concept → 32×32-cell chunks → A seamless world you can walk

World Route Editor 2.0.0 · US$9.97 · 繁中 / English · [繁體中文](README.zh-TW.md) · [itch.io](https://hina1221.itch.io/world-route-editor)

![原創海角概念圖 · Original cape concept](01-cape.png)

把自己畫的地圖或有權使用的 AI 概念圖帶進桌面瀏覽器。沿著海岸圈出地形，在房屋之間畫出能走的路，再親自走過切片邊界，看看哪裡需要修。

Bring your own drawing or a licensed AI concept into a desktop browser. Trace the coast, paint a path between houses, then walk across a chunk boundary to check the route.

## 先畫路，再試走 · Paint a route and test it

解壓後開啟 world-route-editor/assets/World-Route-Editor.html。預設「世界地圖設計」。每片預設 32×32 格，每格 8 像素時，完整一片就是 256×256 像素。末片保留實際尺寸。

Extract the ZIP and open the HTML file above. World Map Design opens first. At eight pixels per cell, each full chunk covers 256×256 pixels. Edge chunks keep the remaining pixels.

![世界工作區 · World Map Design](03-world.png)

用套索圈出草原、雪地或村莊，放開即閉合。顏色建議在本機比對色彩，請自行修正。新圖預設阻擋。切回「通行與標記」，畫出可走格、放起點，核對遮罩後按「試走」。地形標註不會替你開路或生成房屋。

Release the lasso to close a region. Check any local color suggestions. Imported images start blocked. In Collision & pins, paint walkable cells and place a start. Confirm the mask and choose Walk. Labels alone do not create paths or buildings.

![海角地形標註 · Cape terrain labels](02-lasso.png)

沿海向右走，世界格從 (127,53) 到 (128,53)，片座標由 (3,1) 變成 (4,1)。這段示範只畫了沿岸通道。

One step from (127,53) to (128,53) crosses from chunk (3,1) to (4,1) without a portal. This example tests a short coastal path.

![實際按鍵試走取樣 · Keyboard walk, sampled steps](14-cross.gif)

## 什麼時候共用圖塊？ · When does sharing help?

切片 ZIP 每片一張 PNG。圖塊共用 ZIP 只共用尺寸及 RGBA 完全相同的格。林湖範例的世界格 (6,0) 和 (33,0) 分屬兩片，都引用圖塊 ID 1。6,868 格只需 19 種圖塊。海角圖的 24,576 格全都不同，直接切 PNG 反而少 134,111 bytes。

Tile ZIP stores one PNG per chunk. Shared tiles ZIP reuses only cells with identical dimensions and RGBA values. Lake cells (6,0) and (33,0) sit in different chunks but share tile ID 1. Only 19 distinct tiles cover 6,868 cells. All 24,576 cape cells were unique, so ordinary chunks saved 134,111 bytes.

|樣本 / Sample|PNG|JSON|ZIP|初載 / First assets|
|---|---:|---:|---:|---:|
|林湖 Lake|43,089 → 880|18,567 → 32,394|64,300 → 34,768|35,172 → 20,248|
|細紋 Detail|301,251 → 290,079|18,585 → 51,827|322,480 → 343,498|192,700 → 320,686|
|海角 Cape|4,429,694 → 4,429,378|59,326 → 195,661|4,494,184 → 4,628,295|1,801,079 → 4,031,637|

單位為 bytes。每組由一般切片到共用圖塊。初載計算解包後的 manifest、起點周圍最多九片索引和所需圖片或整頁圖集。編輯時讀入全圖，試走保留本機編碼資料。這不是網路串流或總記憶體用量。

Values are bytes, ordinary chunks → shared tiles. First assets include the unpacked manifest, up to nine nearby chunk indexes and required images or full atlas pages. Editing loads the full image. Walking keeps encoded data locally. These figures measure neither network streaming nor total memory.

原圖與編輯資料請另外保存整圖 JSON。兩種 ZIP 是引擎交接資料。保留原始 PNG 及獨立備份。

Save image JSON separately to keep the original and edits. Both ZIP formats are runtime handoffs. Keep the source PNG and a backup.

## 從黃昏走到夜晚 · Dusk, night and exploration

調整時間、速度及探索霧濃淡。走過會揭露，村莊可免探索霧，夜色仍會改變。光照和探索只供預覽。

Change the clock, speed and fog density. Walking reveals the map. Villages can stay fog-free while following the day cycle. Lighting and exploration state are preview-only.

![黃昏 · Dusk](05-dusk.png)

![入夜與探索 · Night and exploration](06-fog.png)

## 區塊地圖設計 · Area Map Design

想逐區設計，可以切到舊卡片模式。接通出口、指定種子、生成世界，試走後沿路返回。相對出口且配置相容時可連續行走，其他布局使用區域切換。切換分頁保留當次進度，關閉前兩份專案各自另存。區塊模式保存 Route JSON 與種子。

Switch to cards to build one region at a time. Link exits, choose a seed, generate the world and walk back. Compatible opposing exits support continuous travel. Other layouts use area transitions. Switching tabs preserves the current session. Save both projects separately before closing. Keep the area Route JSON and seed.

![區塊卡片與連結 · Area cards and links](04-area.png)

同一段岸線可以指定為海或湖。下面兩張動圖取自同一鏡頭，沙岸有細浪，灰褐湖岸只留漣漪。動圖為實際畫面取樣，匯出 PNG 是靜態圖。

Compare sea waves and lake ripples from the same viewpoint. GIFs sample the running preview. Exported PNGs are static.

![海浪 · Waves](15-sea.gif)

![湖岸漣漪 · Lake ripples](16-lake.gif)

## 村莊、坡階與地底 · Villages, elevation and floors

在普通村莊配置住宅、商店與鐵匠鋪，選擇屋頂、牆面、門窗和朝向。「城鎮」地形只鋪地表。屋簷提供局部遮擋。

Place homes, shops and forges in a regular village. Choose roofs, walls, doors, windows and facing. Town terrain alone paints ground. Eaves partially overlap the walk marker.

![可換部件與四向入口 · Interchangeable parts and entrances](13-village.png)

用坡道或石階連接高差，檢查牆壁和射線。指定地表入口，建立山洞或石砌地監，逐層設定上下樓梯並折返。上樓階面抬高，下樓逐階變暗。

Connect elevations, test walls and sight lines, then place a surface entrance. Build cave or masonry floors with linked stairs. Raised steps lead up and recessed steps lead down.

![高程石階 · Elevation steps](09-steps.png)

![山洞 · Cave floor](07-cave.png)

![石砌地監 · Masonry dungeon](08-masonry.png)

## 區域風貌 · Area terrain

![熔岩與暗岩 · Lava fissures](10-volcano.png)

![水底遺跡 · Underwater ruins](11-underwater.png)

![冰裂與雪脊 · Ice fractures and snowdrifts](12-snow.png)

以上區塊美術使用 2D 繪製。整圖模式的套索不會將圖片自動套用這些效果。遊戲端需自行實作載入、動態與碰撞。Godot 4 範例限地表白模，未支援地下樓層或整圖匯入。

These are 2D area tools. Lasso labels do not apply area rendering to an imported picture. Runtime loading, animation and collision require engine integration. The Godot 4 blockout covers the surface only. It does not import image projects or underground floors.

快速指南和主要說明含中英文，部分技術參考僅有單一語言。舊 PDF 只供早期區塊工具參考。編輯器離線使用，概念圖需自備，無須 API 金鑰。

Quick start and main instructions include English and Traditional Chinese. Some technical notes are in one language. The legacy PDF covers earlier area tools. Bring your own artwork. The offline editor needs no API key.

[itch.io · World Route Editor](https://hina1221.itch.io/world-route-editor)

World-Route-Editor-2.0.0.zip · 3330505 B · SHA-256

`27d127924383cbe86d40989b2a82a26d35734657ee8701bfcbf16b79862f5baf`

## 區塊工具示範 · Area mode tutorial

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

