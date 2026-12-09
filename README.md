# Ting-Lin Wu 吳定霖 — personal website

純靜態網站（`index.html` + `style.css`），不需要 build，由 GitHub Pages 發佈在
<https://morris0401.github.io/>。

## 更新網站

GitHub Pages 從 `main` 分支的根目錄發佈。改完檔案後推上 `main`，約一分鐘後網站就會更新：

```bash
git clone https://github.com/morris0401/morris0401.github.io.git
cd morris0401.github.io
# 編輯 index.html / style.css ...
git add .
git commit -m "Update website"
git push
```

本機預覽：直接用瀏覽器打開 `index.html` 即可。

## 之後要加內容

`index.html` 裡每個還沒用到的區塊（連結、大頭照、Research interests、About、
Publications、Projects、Experience、Awards）都已經寫好範本並註解掉，
填好內容後把 `<!--` 和 `-->` 拿掉就會顯示。

- 大頭照：放到 `images/profile.jpg`，再取消 header 裡 `<img class="avatar">` 的註解。
- 學歷日期：填在 Education 每列的 `<div class="when">` 裡。
