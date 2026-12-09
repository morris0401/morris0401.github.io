# Ting-Lin Wu 吳定霖 — personal website

純靜態網站（`index.html` + `style.css`），不需要 build，直接用 GitHub Pages 發佈。

## 發佈到 GitHub Pages

1. 在 GitHub 建一個 **public** repo，名稱必須是 `morris0401.github.io`
   （例如帳號是 `morris0401`，repo 就叫 `morris0401.github.io`）。
2. 把這個資料夾的檔案推上去（`index.html`、`style.css`、`.nojekyll`、`images/`）：

   ```bash
   git init
   git add .
   git commit -m "Initial personal website"
   git branch -M main
   git remote add origin https://github.com/morris0401/morris0401.github.io.git
   git push -u origin main
   ```

3. Repo → **Settings → Pages** → Source 選 *Deploy from a branch*，Branch 選 `main` / `(root)`。
4. 約一分鐘後網站會出現在 `https://morris0401.github.io/`。

## 之後要加內容

`index.html` 裡每個還沒用到的區塊（連結、大頭照、Research interests、About、
Publications、Projects、Experience、Awards）都已經寫好範本並註解掉，
填好內容後把 `<!--` 和 `-->` 拿掉就會顯示。

- 大頭照：放到 `images/profile.jpg`，再取消 header 裡 `<img class="avatar">` 的註解。
- 學歷日期：填在 Education 每列的 `<div class="when">` 裡。
