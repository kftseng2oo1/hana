# 旅遊備忘錄 PWA

2026/08/26–08/29 沖繩四天三夜的離線備忘錄：行程、航班住宿、交通時刻表連結、花費統計、證件保管、出國清單。

## 內容

| 檔案 | 用途 |
| --- | --- |
| `index.html` | 全部 UI 與邏輯（單檔，ES5，無外部相依） |
| `manifest.webmanifest` | PWA 安裝設定 |
| `sw.js` | Service Worker，app shell 快取優先 |
| `icon-192.png` / `icon-512.png` / `icon-512-maskable.png` | 安裝圖示 |
| `apple-touch-icon.png` / `favicon-32.png` | iOS 主畫面與瀏覽器圖示 |

全部使用相對路徑，放在 GitHub Pages 的子目錄也能運作。

## 部署到 GitHub Pages

```bash
cd okinawa-memo
git init
git add .
git commit -m "沖繩備忘錄 PWA"
git branch -M main
git remote add origin https://github.com/kftseng2oo1/okinawa-memo.git
git push -u origin main
```

推上去之後到 repo 的 **Settings → Pages**，Source 選 `Deploy from a branch`，分支選 `main` / `(root)`，存檔等一兩分鐘。

網址：`https://kftseng2oo1.github.io/okinawa-memo/`

## iOS 安裝

Safari 開啟網址 → 分享 → 加入主畫面。之後開啟即為全螢幕，離線也能用。

## 資料保存

- 勾選清單、花費、匯率、預算、隨手記：`localStorage`
- 證件照片：`IndexedDB`（自動壓縮至長邊 1400px 的 JPEG）
- AI 智慧帶入：照片與文字送到 arcar Worker 讀取內容後，自動分類到航班住宿、花費、證件（含護照號碼／效期、保單）與隨手記，每筆可先修改再加入
- 全部只存在該裝置的瀏覽器，不會上傳任何伺服器；清除瀏覽資料或換裝置就會消失

## 改版

改完 `index.html` 後，把 `sw.js` 裡的 `VERSION` 加一（例如 `oki-memo-v2`）再推，使用者下次開啟會看到「有新版本，點此更新」。
