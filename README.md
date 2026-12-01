# ArkPilot 方舟領航員

ARK: Survival Evolved（舊版方舟）的路線規劃與遊戲內導航工具。目前支援 Aberration 的充電節點。

## 下載

到 [Releases](https://github.com/craz1gre0/ArkPilot/releases) 下載最新的 `ArkPilot-<版本>.exe`（例如 `ArkPilot-0.9.7-beta.exe`），雙擊就能用，不用安裝。之後有新版本時，程式會在啟動時詢問是否更新。

> ⚠️ **只能在「沒有開 BattlEye」的伺服器使用。** 程式會讀取遊戲記憶體來取得座標與面向，在開 BattlEye 的伺服器使用可能被踢出或封號。偵測到 BattlEye 時程式會自動停止讀取。

## 功能

- 在地圖上圈選充電節點，自動規劃最短路線（已知高度時會計入上下距離）
- 遊戲上方導航面板：方向箭頭、距離、往上／往下
- 左下角小地圖（跟隨人物）
- 透視標示節點、寶箱和神器（隔牆可見），直接畫在遊戲畫面裡，轉視角不延遲
- 到達自動換下一站、冷卻計時提醒回第一站
- 座標導航：在「座標」頁或遊戲裡按 Ctrl+Alt+G 輸入座標，直接導航到那個點
- 準星對準寶箱時列出內容（單人模式或自己開房時）
- 對準寶箱時顯示路徑（預設關閉，洞穴迷宮用）

## 使用需求

- Windows 10 / 11（64 位元）
- Steam 版 ARK: Survival Evolved，視窗模式設為「無邊框視窗」（全螢幕時面板和小地圖無法顯示在遊戲上）
- 第一次開啟若出現「Windows 已保護您的電腦」，點「其他資訊 → 仍要執行」

地圖與節點資料來源：[ark.wiki.gg](https://ark.wiki.gg/wiki/Resource_Map/Aberration)（CC BY-SA）。
