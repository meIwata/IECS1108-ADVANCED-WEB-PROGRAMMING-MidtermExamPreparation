# 圖片展示系統需求說明（Vue 模組化版本）

## 技術要求
- 使用 JavaScript、HTML5、CSS3 與 Vue 3 框架開發（建議使用 [Vue CLI](https://cli.vuejs.org/) 或 Vite）。
- 採用**單檔元件（Single File Component, SFC）**方式開發，並進行**模組化拆分**。
- 圖片展示區需使用 CSS Flex 排版，實現響應式設計。
- 圖片區域與按鈕區域需置中顯示（建議使用 `justify-content: center;`）。

## 專案檔案結構建議
```
src/
├── assets/
│   └── images.js          // 圖片資料（可用 JS 陣列管理）
├── components/
│   ├── ImageGallery.vue   // 圖片展示元件
│   ├── FilterButtons.vue  // 篩選按鈕元件
│   └── ImageCard.vue      // 單一圖片元件
├── App.vue                // 主組件
├── main.js                // 程式進入點，掛載 Vue
└── index.html             // Vue 掛載點
```

## 元件拆分與設計
### 1. FilterButtons.vue
- 呈現三個分類按鈕
- 使用 `props` 接收當前選擇，`emit` 發送切換事件給父組件

### 2. ImageGallery.vue
- 接收圖片陣列資料（由父層傳入）
- 根據 props 或 data 決定顯示哪些圖片
- 使用 Flex + 響應式設計呈現多欄圖片
- 依序渲染多個 **ImageCard**

### 3. ImageCard.vue
- 呈現單張圖片、陰影與 hover 動畫效果

### 4. App.vue
- 負責管理當前分類（全部 / 自然 / 城市）
- 管理所有圖片資料（可集中於此或拆到 `assets/images.js`）
- 組合 FilterButtons 與 ImageGallery

## 功能需求
- 共 8 張圖片，分為「自然風景圖」(5 張) 與「城市風景圖」(3 張)。
- 頁面上方有三個按鈕（全部圖片、自然風景圖、城市風景圖），點擊可切換篩選。
- 圖片資料格式如下（src、alt、class）：
   - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/01%20自然風景圖" alt="01自然風景圖" class="nature">`
   - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/02%20自然風景圖" alt="02自然風景圖" class="nature">`
   - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/01%20城市風景圖" alt="01城市風景圖" class="city">`
   - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/03%20自然風景圖" alt="03自然風景圖" class="nature">`
   - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/02%20城市風景圖" alt="02城市風景圖" class="city">`
   - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/04%20自然風景圖" alt="04自然風景圖" class="nature">`
   - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/05%20自然風景圖" alt="05自然風景圖" class="nature">`
   - `<img src="https://placeholder.pics/svg/400x300/DEDEDE/555555/03%20城市風景圖" alt="03城市風景圖" class="city">`

## 版面與互動設計
- 圖片區域最大每列最多 4 張。
- 視窗縮小時自動變成 2 欄，最小為 1 欄（手機）。
- 每張圖片有陰影效果。
- 滑鼠移到圖片上時，圖片會以 scale、transition 動畫放大，並移除陰影。
- 按鈕區域、圖片區域皆置中。

## 響應式設計
- 在桌機、平板、手機下，圖片排列自動調整，維持良好瀏覽體驗。

---

### 補充說明
- **請依據以上結構與元件設計需求，進行 Vue SFC 元件化開發。**
- **各元件之間請使用 props、emit、slot 等標準 Vue 溝通方式。**
- **main.js 請正確引入 App.vue 並掛載於 #app。index.html 需包含 `<div id="app"></div>`。**