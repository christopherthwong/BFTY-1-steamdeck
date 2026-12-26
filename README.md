# 戰鬥妖精-太妍 0.4.35

私人原型。最終商業版會換原創名，或者俾玩家自己命名；
預設人格俾玩家揀，Christopher 嘅太妍係專用人格，唔賣唔分享。

## 功能

- **浮面分身**：蝴蝶頭像長駐全屏 game 角落（Steam composition request），
  位置（橫／直 slider）同大細（32–54px）喺 setup 面板調，純顯示唔阻輸入
- **面板**：狀態、電量、陪打次數、打緊邊隻 game
- **數據收集 MVP**：本地記錄 session 開始／存檔活動／結束（分鐘），
  寫入 `~/.battle-fairy-events.jsonl`，唔 cap 圖、唔讀遊戲記憶體、唔上傳
- **GitHub 更新**：面板檢查＋下載安裝，save 同插件分開，更新唔會唔見
- **訊息**：toast 提示（測試提示掣）；未來加語音，暫時用 T2 聲線方向

## 更新過程

- **v0.2**（2026-12-23）：訊息提示原型＋GitHub 更新機制雛形
- **v0.3**（2026-12-23）：全屏啟動器版，加到 Steam 做 non-Steam game；
  顯示時間／電量／陪打次數，可改妖精名（玩家命名原型），save 獨立存
- **v0.4**（2026-12-23）：Decky 插件＋浮面 icon＋toast＋GitHub 更新檢查。
  真機發現：全屏打機幾秒後分身消失（Steam UI 層收起）
- **v0.4.1**（2026-12-24）：更新器指向公開 repo `christopherthwong/BFTY-1-steamdeck`；
  裝 Decky Loader（重設忘記嘅 sudo 密碼、回復 wheel 群組）、插件上機，
  面板／浮面 icon／toast 驗證成功
- **4.1.1**（2026-12-24）：composition request spike——要求 Steam UI 層
  至少保持 Notification 層；真機驗證分身全屏長駐成功
- **4.1.2**：更新檢查修 SSL（系統證書＋curl fallback＋顯示真錯誤）；
  分身大細 slider、位置設定。真機：check 通、安裝 Permission denied、
  touch 拖曳飛左上角
- **4.1.3**：拖曳改相對位移＋門檻；更新改 Decky 目錄（未解決權限）
- **4.1.4**：更新改原地覆寫檔案（仍 Permission denied——插件檔案
  本身唔俾普通用戶寫）
- **4.1.5**：拖曳狀態改 useRef、清走舊左上角位置；長按 lock 成功
- **0.4.16**：版本命名更正（0.4.x）；加 Decky `root` flag，後端以
  管理員權限行，插件自己下載安裝更新終於成功
- **0.4.17**：加 touch 事件試拖曳（Steam UI 唔派移動事件，仍失敗）
- **0.4.18**：改用 setup 橫／直位置 slider 調位，真機確認 work；
  lock/unlock 唔再彈 notice
- **0.4.19**：數據收集 MVP——每 15 秒偵測運行中 game，
  本地日誌 session／存檔活動／時長，面板顯示打緊邊隻
- **0.4.31**：取消 lock 功能同 touch 拖移（slider 校位置已夠），
  分身純顯示唔阻輸入；README 補齊更新過程
- **0.4.32**：HP 改行方案2——插件後端直接 tail `UE4SS.log` 抓
  `[BattleFairy] HP=`（mod v3 唔使換，已 print 緊），處理 log 重置
  seek 歸零、SD 卡掛載路徑（`/run/media/deck/<label>`）同
  libraryfolders 額外 library；扣血氣泡顯示扣血量同剩餘 HP，
  面板顯示 `log✓`／搵唔到 log 時顯示搜尋路徑數。另預留解析
  `[BattleFairy] {"hp": ...}` JSON 行（Data Bus 傳輸日後可換）

## 安裝

1. 先裝 Decky Loader（Desktop Mode 跟 decky.xyz 官方安裝器，
   過程可能要設定 sudo 密碼）。
2. Game Mode 撳「…」→ 插頭圖示 → 齒輪 → Developer → 開 Developer Mode →
   Install Plugin from File，揀 `battle-fairy-decky.zip`。
3. 之後更新喺面板撳「檢查 GitHub 更新」→「下載並安裝更新」→ 重開機。

## GitHub repo 設定

Repo：`christopherthwong/BFTY-1-steamdeck`（公開，只放程式，
唔放私人記憶／靈魂包／遊戲數據）

repo 根目錄至少要有 `version.json` 同 `battle-fairy-decky.zip`；
`battle-fairy-decky/` 係插件原始碼。

出新版流程：改版本號 → build → 打包 zip → 上傳覆蓋 → Deck 檢查更新。

## 開發

```bash
cd battle-fairy-decky
npm install --ignore-scripts
npm run build   # 產出 dist/index.js
```

- **0.4.32**（2026-12-25）：插件 tail UE4SS.log 抓 HP，真機驗證扣血／死亡氣泡彈出
- **0.4.33**（2026-12-25）：加速（mod 250ms／後端 0.25s／前端 0.3s poll）＋面板即時數據窗（扣血／回血／入 game 事件流）
- **0.4.34**（2026-12-26）：Tailscale 數據出口——後端 HTTP /state 淨綁 tailnet 地址，太妍即時讀 game/HP/中招/事件流
- **0.4.35**（2026-12-26）：座標/最大HP（mod v5）、死亡統計、save 等級+任務標記入 /state
