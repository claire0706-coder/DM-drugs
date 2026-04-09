# 糖尿病藥物互動小遊戲

## 檔案位置

- [index.html](/Users/slh/Desktop/大學/大四下/小討/糖尿病藥物互動小遊戲/index.html)

## 先在本機打開

直接雙擊 `index.html`，或在終端機執行：

```bash
open /Users/slh/Desktop/大學/大四下/小討/糖尿病藥物互動小遊戲/index.html
```

## 這個小遊戲目前有什麼

- 3 題互動題
- 每題選完會立即顯示講解
- 最後有總整理頁
- 手機版友善
- 純 HTML/CSS/JS，不需要安裝套件

## 如果要變成可分享連結

最簡單免費的方法是 `GitHub Pages`。

### 方法

1. 建一個 GitHub repository
2. 把這個資料夾內容上傳
3. 在 GitHub repository 的 `Settings > Pages`
4. Source 選擇部署 branch
5. 幾分鐘後就會得到一個公開網址

### 最省事的做法

如果你不想自己慢慢搬檔案，可以直接把整個資料夾壓縮上傳到新的 repository 解開，或把裡面的兩個檔案直接拖進去：

- `index.html`
- `.nojekyll`

### 如果你想用指令

先在 GitHub 建一個新的空 repository，然後在終端機執行：

```bash
cd /Users/slh/Desktop/大學/大四下/小討/糖尿病藥物互動小遊戲
git init
git add .
git commit -m "Add diabetes drug interactive game"
git branch -M main
git remote add origin <你的 GitHub repository URL>
git push -u origin main
```

接著到 GitHub：

1. `Settings`
2. `Pages`
3. `Build and deployment` 的 source 選 `Deploy from a branch`
4. Branch 選 `main`，folder 選 `/ (root)`
5. 儲存後等待幾分鐘

之後網址通常會長得像：

```text
https://你的 GitHub 帳號.github.io/你的 repository 名稱/
```

### 目前我已經幫你準備好的部分

- 這個網站是純靜態頁面，可直接放上 GitHub Pages
- 已加入 `.nojekyll`，避免 GitHub Pages 對靜態檔案做額外處理
- 不需要安裝 Node、套件或後端服務

## 也可以用的免費平台

- Netlify
- Vercel

這種純靜態單頁網站，免費方案通常就夠用了。

## 如果還要再調整

接下來還可以做：

- 改成更像遊戲的視覺
- 改題目文字
- 加入王先生 case 情境版
- 加入 QR code 區塊
- 改成中英雙語版
