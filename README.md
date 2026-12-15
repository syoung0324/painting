# 🎨 多人同步小畫家 (Multiplayer Sync Painting)

一款輕量、免安裝的多人即時協作線上畫板，支援電腦滑鼠與手機／平板觸控繪圖，透過 **Firebase Realtime Database** 實現跨裝置毫秒級筆跡同步與多畫布分頁管理。

---

## ✨ 核心功能

* **毫秒級跨裝置即時同步**
  * 採用 Firebase Realtime Database WebSocket 長連線，每 `35ms` 串流傳輸座標，多人同時繪畫無每日讀寫次數限制。
  * 內建序列化傳輸佇列與連線狀態指示燈（已連線／重新連線中／權限提示），確保筆跡連續不漏點。
* **多畫布分頁管理**
  * 支援同時建立多張獨立畫布，所有連線裝置即時同步分頁狀態。
  * 點擊分頁旁的 `✎` 圖示或雙擊分頁名稱即可行內修改畫布名稱。
* **完整繪圖工具組**
  * **9 款精選色票**：深紅色、黃色、橘色、深藍色、深綠色、灰色、咖啡色、黑色、紫色。
  * **3 段筆觸粗細**：細（`4px`）、適中（`8px`）、粗（`14px`），附即時視覺預覽選單。
  * **橡皮擦工具**：固定 `22px` 筆徑，切換時自動隱藏粗細選單並切換專屬 SVG 游標。
* **跨螢幕等比例零誤差適應**
  * 統一採用 `960 × 620` 邏輯畫布座標並依視窗動態等比例縮放，確保不同尺寸的電腦螢幕與手機觸控落點 100% 一致。
* **畫布管理與輸出**
  * **清空目前畫布**：透過世代標記（`clearEpoch`）同步清除所有裝置上的當前畫布內容。
  * **下載圖片**：一鍵將目前畫布匯出為以分頁命名的 `.png` 圖檔。

---

## 🛠️ 技術架構

* **前端介面**：原生 HTML5 / CSS3 / Vanilla JavaScript（ES Modules）
* **繪圖引擎**：HTML5 `<canvas>` 2D Context（路徑平滑抗鋸齒與 `requestAnimationFrame` 決定性重繪）
* **後端同步**：Firebase Realtime Database（`asia-southeast1` 新加坡節點）
* **靜態託管**：GitHub Pages（`syoung0324/painting`）

---

## ⚙️ Firebase Realtime Database 設定

若需自行部署或調整資料庫權限，請於 Firebase Console 的 **Realtime Database → 規則** 中確認讀寫權限已開啟：

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
