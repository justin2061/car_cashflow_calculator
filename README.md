# 車輛現金流比較計算器 (Car Cashflow Calculator)

一個用來比較 **兩輛車真實每月總現金流** 的小工具，會同時考慮：

- 貸款本金與月付金額
- 能源成本（電價 / 油價、電耗 / 油耗）
- 保險費用
- 保養費用

支援電動車與燃油車的快速比較，幫助你評估哪一輛車在每個月的現金流壓力較小。

---

## 功能特色

- **雙車比較**：車輛 A / 車輛 B 並排輸入與比較
- **電動車 / 燃油車切換**：勾選電動車會自動套用電價與電耗等相關欄位
- **詳細成本拆解**：貸款、能源、保險、保養逐項列出
- **每月總現金流**：計算並比較兩車的真實每月總支出
- **視覺化表格**：使用 Tailwind CSS 美化表格與結果呈現

---

## 技術棧

- 純前端靜態頁面
  - HTML5
  - JavaScript (Vanilla JS)
  - [Tailwind CSS](https://tailwindcss.com/) CDN 版
- 無需後端與資料庫
- 適合直接部署到 Netlify / GitHub Pages / 任何靜態網站託管服務

---

## 專案結構

```text
car_cashflow_calculator/
├─ car_cashflow_calculator.html  # 主頁面與所有程式邏輯
└─ README.md                     # 專案說明文件
```

---

## 本機使用方式

因為是純靜態頁面，使用方式非常簡單：

1. 下載或 clone 這個專案資料夾。
2. 在檔案總管中直接 **雙擊開啟** `car_cashflow_calculator.html`，或用瀏覽器開啟。
3. 在頁面中輸入：
   - 車輛價格、頭期款、貸款利率與期數
   - 電價 / 油價、電耗 / 油耗
   - 保險與保養費用
4. 點擊「計算現金流比較」按鈕，即可看到詳細比較結果與每月節省金額。

> 如果你有安裝 VS Code 之類的編輯器，也可以開啟 Live Server 來預覽，但不是必須的。

---

## 自訂與延伸

你可以依需求修改以下內容：

- **預設數值**：
  - 在 `car_cashflow_calculator.html` 中，調整各個 `<input>` 的 `value` 屬性，例如車價、頭期款、利率、能源成本等。
- **顯示文字**：
  - 修改標題、說明文字或按鈕文字，以符合你的使用情境。
- **樣式風格**：
  - 調整 Tailwind CSS 類別，或改用自訂 CSS。

---

## 部署到 Netlify

本專案是單一 HTML 靜態頁面，非常適合部署到 Netlify。

### 方法一：透過 Netlify 網站 UI（適合不使用 CLI 的情境）

1. 登入 [Netlify](https://www.netlify.com/)。
2. 建立一個新站台：
   - 點選 **"Add new site" → "Deploy manually"**。
3. 將整個 `car_cashflow_calculator` 資料夾壓縮或直接拖曳：
   - 把包含 `car_cashflow_calculator.html` 的資料夾拖到 Netlify 上傳區域。
4. 等待部署完成後，Netlify 會給你一個網址，例如：
   - `https://your-site-name.netlify.app/`

### 方法二：使用 Netlify CLI（進階用戶）

1. 全域安裝 Netlify CLI：

   ```bash
   npm install -g netlify-cli
   ```

2. 在專案根目錄登入 Netlify：

   ```bash
   netlify login
   ```

3. 初始化並部署：

   ```bash
   # 第一次
   netlify init

   # 設定：
   # - Build command: 留空 (這個專案不需要 build)
   # - Publish directory: .

   # 部署
   netlify deploy --prod
   ```

4. 完成後 CLI 會顯示正式網址，之後修改檔案再執行 `netlify deploy --prod` 即可重新部署。

---

## SEO 建議

本專案已在 `<head>` 中加入常見的 SEO / Open Graph `meta` 標籤，包括：

- `title`
- `meta name="description"`
- `meta name="keywords"`
- `meta property="og:title"`
- `meta property="og:description"`
- `meta property="og:type"`

若你已經有固定網域，建議再自行加上：

- `link rel="canonical"`
- `meta property="og:url"`

---

## 授權

此專案目前未明確標註授權條款，請依你的實際需求決定是否公開或修改授權內容。
