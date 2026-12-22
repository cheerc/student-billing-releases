# student-billing-releases

學生收費核對工具的 Windows 可攜版下載處。這裡只放建置好的 zip，沒有原始碼；已安裝的版本從這裡的 latest Release 自動更新。

下載：到 [Releases](https://github.com/cheerc/student-billing-releases/releases) 下載最新版的 `StudentBilling-vX.Y.Z-win-x64.zip`，解壓縮後點兩下 `StudentBilling.exe`。

## 發佈方式（維護者）

兩個只能手動觸發的 workflow，網頁的 Actions 頁或 `gh` 都能啟動。發佈只需要第一個。

- `build-windows.yml`：從原始碼 repo 建置 zip、檢查內容、跑 smoke test，通過後直接發成正式版並設為 latest（已安裝版本隨即更新）；取消勾選 `publish` 則只建置與測試。
- `set-release-state.yml`：發現壞版時把它改回 pre-release，或之後恢復為 latest。

完整步驟與指令在原始碼 repo 的 `web/README.md` §8「發佈新版本 SOP」。
