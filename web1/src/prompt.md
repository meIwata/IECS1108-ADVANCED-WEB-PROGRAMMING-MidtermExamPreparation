# 圖片展示系統需求說明

## 技術要求
- 使用 JavaScript、HTML5、CSS3 與 Vue 框架實作。
- 圖片展示區需使用 CSS Flex 排版，實現響應式設計。
- 圖片區域與按鈕區域需置中顯示（建議使用 `justify-content: center;`）。

## 專案啟動與入口設定
- main.js 需正確引入並掛載 App.vue 至 #app。
- index.html 需包含 `<div id="app"></div>` 作為 Vue 掛載點。

## 功能需求
1. **圖片數量與分類**
    - 共 8 張圖片，分為「自然風景圖」(5 張) 與「城市風景圖」(3 張)。
2. **篩選按鈕**
    - 頁面上方有三個按鈕：
        - 全部圖片：顯示 8 張圖片
        - 自然風景圖：僅顯示 5 張自然風景圖
        - 城市風景圖：僅顯示 3 張城市風景圖
    - 點擊按鈕可切換顯示對應分類的圖片。
3. **圖片資訊**
    - 圖片資料如下（src、alt、class）：
        - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/01%20自然風景圖" alt="01自然風景圖" class="nature">`
        - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/02%20自然風景圖" alt="02自然風景圖" class="nature">`
        - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/01%20城市風景圖" alt="01城市風景圖" class="city">`
        - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/03%20自然風景圖" alt="03自然風景圖" class="nature">`
        - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/02%20城市風景圖" alt="02城市風景圖" class="city">`
        - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/04%20自然風景圖" alt="04自然風景圖" class="nature">`
        - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/05%20自然風景圖" alt="05自然風景圖" class="nature">`
        - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/03%20城市風景圖" alt="03城市風景圖" class="city">`

## 版面與互動設計
- 圖片區域最大為 每列最多 4 張。
- 隨視窗縮小，圖片區自動調整為 2 column，最小為 1 column（手機裝置）。
- 每張圖片有陰影效果。
- 滑鼠移到圖片上時，圖片會以 scale、transition 動畫放大，並移除陰影。

## 響應式設計
- 請確保在不同裝置（桌機、平板、手機）下，圖片排列能自動調整，維持良好瀏覽體驗。
