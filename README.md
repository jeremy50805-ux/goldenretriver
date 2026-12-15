# 粉紅緞帶：路邊的塑膠黃金獵犬

以塑膠黃金獵犬照片為題材的繁體中文文字冒險恐怖遊戲。

- 36 個劇情節點、7 種結局（含真結局與 Stage 4 全黑壞結局）
- 理智／親近度／線索／Stage 1–4 階段系統，選擇影響結局
- 19 張照片全部入劇情，圖片已內嵌於單一 `index.html`（約 2.7 MB）
- 打字機效果、數字鍵 1–4 選擇、自動存檔（localStorage）、結局收集、WebAudio 環境音
- 無後端、無外部 CDN／字體，可直接部署到 GitHub Pages

## 部署到 GitHub Pages（github.io）

### 方法一：專案網站（最常見）

1. 在 GitHub 建立一個新的 repository，例如 `pink-ribbon`。
2. 把本資料夾裡的檔案上傳到 repo 根目錄，至少要有：
   - `index.html`
   - `.nojekyll`（避免 GitHub Pages 用 Jekyll 處理檔案）
   - `README.md`（可選）
3. 進入 repo 的 **Settings → Pages**。
4. **Build and deployment → Source** 選 **Deploy from a branch**。
5. Branch 選 `main`、資料夾選 `/ (root)`，按 **Save**。
6. 等一兩分鐘，網址會是：
   `https://<你的帳號>.github.io/pink-ribbon/`

### 方法二：個人網站

把 repo 名稱取為 `<你的帳號>.github.io`，同樣上傳 `index.html` 並開啟 Pages，
網址就是 `https://<你的帳號>.github.io/`。

## 本地遊玩

直接用瀏覽器打開 `index.html` 即可。進度與結局收集儲存在瀏覽器 localStorage，
換瀏覽器或清除網站資料後會重置。

## 操作

- 點文字：跳過打字機效果，顯示全文
- 點選項或按數字鍵 `1`–`4`：做出選擇
- 建議戴耳機，並開啟遊戲內的環境音
