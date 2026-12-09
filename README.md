# Chapter 8 Krylov Methods — 互動學習網站

數值線性代數第 8 章的互動學習網頁（中文 / English 可切換）。內容依序涵蓋 sparse matrices、power iteration、
Krylov subspace、Arnoldi iteration、GMRES、MINRES / conjugate gradients、matrix-free image deblurring 與
preconditioning；每一節都有在瀏覽器裡即時計算的實驗與自我檢測小題。

整個網站只有一個檔案 `index.html`，數學公式用 KaTeX（從 cdnjs 載入），不需要任何建置步驟。

## 上傳到 GitHub Pages

1. 登入 GitHub，按右上角 **+ → New repository**。
   - Repository name：例如 `nla-krylov`
   - 選 **Public**
   - 其他選項不用勾，按 **Create repository**。
2. 在新 repository 的頁面點 **uploading an existing file**（或 **Add file → Upload files**），
   把這個資料夾裡的 `index.html`、`README.md` 拖進去，按 **Commit changes**。
   - `.nojekyll` 是隱藏檔，拖不進去也沒關係（它只是告訴 GitHub 不要加工這個網站）。
3. 到 **Settings → Pages**：
   - Source 選 **Deploy from a branch**
   - Branch 選 **main**，資料夾選 **/ (root)**，按 **Save**。
4. 等一兩分鐘，重新整理 Settings → Pages，上方會出現網址：
   `https://<你的帳號>.github.io/nla-krylov/`

## 放到 Google Sites

- **嵌入**：Google Sites 編輯頁 → 右側 **插入 → 嵌入 → 依網址**，貼上上面的網址，插入後把嵌入框拉大（尤其是高度）。
- **按鈕**：**插入 → 按鈕**，連結填上面的網址，學生點了會開新分頁。

## 之後要更新

在 repository 裡打開 `index.html` → **Add file → Upload files** 上傳新版同名檔案覆蓋，
Commit 後一兩分鐘網站就會更新。
