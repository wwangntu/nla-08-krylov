# Chapter 8 Krylov Methods — 互動學習網站

網址：<https://wwangntu.github.io/nla-08-krylov/>

數值線性代數第 8 章的互動學習網頁（中文 / English 可切換）。內容依序涵蓋 sparse matrices、power iteration 與
inverse iteration、Krylov subspace、Arnoldi iteration、用 Ritz values 近似 eigenvalues（Exercise 8.4.7）、GMRES、
Lanczos / MINRES / conjugate gradients、matrix-free image deblurring 與 preconditioning。每一節都有在瀏覽器裡
即時計算的實驗與自我檢測小題，程式範例使用 Python（NumPy / SciPy）。

整個網站只有一個檔案 `index.html`，數學公式用 KaTeX（從 cdnjs 載入），不需要任何建置步驟。
`.nojekyll` 告訴 GitHub Pages 直接發佈檔案，不要經過 Jekyll 處理。

## 自己架一份到 GitHub Pages

1. 登入 GitHub，按右上角 **+ → New repository**。
   - Repository name：例如 `nla-krylov`
   - 選 **Public**
   - 其他選項不用勾，按 **Create repository**。
2. 在新 repository 的頁面點 **uploading an existing file**（或 **Add file → Upload files**），
   把這個資料夾裡的 `index.html`、`README.md` 拖進去，按 **Commit changes**。
   - `.nojekyll` 是隱藏檔，拖不進去也沒關係；這個網站沒有它也能正常顯示。
3. 到 **Settings → Pages**：
   - Source 選 **Deploy from a branch**
   - Branch 選 **main**，資料夾選 **/ (root)**，按 **Save**。
4. 等一兩分鐘後重新整理 Settings → Pages，上方會出現網址，例如
   `https://<你的帳號>.github.io/nla-krylov/`。

## 放到 Google Sites

- **嵌入**：在 Google Sites 編輯頁右側選 **插入 → 嵌入 → 依網址**，貼上網站網址；插入後把嵌入框拉大，尤其是高度。
- **按鈕**：選 **插入 → 按鈕**，連結填網站網址；學生點按鈕後會在新分頁開啟網站。

## 更新網站

在 repository 頁面選 **Add file → Upload files**，上傳新版的 `index.html`（同名檔案會被覆蓋），
按 **Commit changes**，一兩分鐘後網站就會更新。
