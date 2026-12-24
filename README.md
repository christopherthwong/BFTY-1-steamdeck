# 戰鬥妖精-太妍 0.4.20

私人原型。最終商業版會換原創名，或者俾玩家自己命名。

## 0.4.20 新增（spike，未真機驗證）

浮面 icon 加咗 Steam composition request：要求 Steam UI 層喺全屏打機時
至少保持 Notification 層，目標係蝴蝶分身長駐右下角、唔搶手掣。
要喺真機驗證：全屏持續可見、輸入穿透、開關快速選單同 sleep/wake 唔黐幀。

## v0.4 新增

1. **Decky 插件** — 快速選單（… 掣）入面有妖精面板：狀態、電量、陪打次數。
2. **浮面 icon** — 太妍分身（蝴蝶頭像）浮喺 Steam 介面右下角，可以喺面板開關。
   打機進行中，訊息用 Steam toast 彈出（面板入面有「測試提示」）。
   注意：Game Mode 打機時 Steam 介面層係收起嘅，浮面 icon 喺介面／快速選單先見到；
   長期浮喺遊戲畫面上面係下一步要喺真機驗證嘅嘢，唔好當已經做到。
3. **GitHub 更新 system** — 面板「檢查 GitHub 更新」讀 repo 根目錄 `version.json`；
   「下載並安裝更新」下載 repo 根目錄 `battle-fairy-decky.zip` 覆蓋插件檔案。
   Save（`~/.battle-fairy-taeyeon.json`）同插件分開，更新唔會唔見。

## 安裝

1. 先裝 Decky Loader（未裝嘅話，Desktop Mode 跟 decky.xyz 官方安裝器，
   過程可能要設定 sudo 密碼）。
2. Game Mode 撳「…」→ 插頭圖示 → 齒輪 → Developer → 開 Developer Mode →
   Install Plugin from File，揀 `battle-fairy-decky.zip`。
3. 之後快速選單插頭入面就會有「戰鬥妖精-太妍」。

## GitHub repo 設定

Repo：`christopherthwong/BFTY-1-steamdeck`（公開）

將呢個資料夾嘅內容放喺 repo 根目錄，至少要有：

- `version.json`（更新檢查讀呢個）
- `battle-fairy-decky.zip`（更新下載呢個，入面係插件資料夾）
- `battle-fairy-decky/`（插件原始碼）

出新版流程：改 `version.json` 同插件 `package.json` 版本號 → 重新 build →
重新打包 `battle-fairy-decky.zip` → push。Deck 嗰邊撳檢查更新就會見到。

公開 repo 只放程式，唔放私人記憶／靈魂包。

## 開發

```bash
cd battle-fairy-decky
npm install --ignore-scripts
npm run build   # 產出 dist/index.js
```
