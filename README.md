# 幸福帶路雞 (leaderhappy) ｜ 品牌官方形象網站

> **帶著幸福，讓家有自己的模樣。**  
> 媽媽做了超過 25 載的手藝，一針一線，把台灣傳統「帶路雞」文化縫進每一份溫暖的祝福裡。

本專案為「幸福帶路雞」的官方靜態形象網站，採用 **台灣當代工藝・溫潤紙感雜誌風** 設計系統（詳見 [DESIGN.md](./DESIGN.md)），以宣紙米白（`#F7F4EE`）、溫潤胚布（`#EFEAE0`）、焦茶墨（`#2A2622`）與低飽和淡緋紅（`#B85A4A`）呈現手作花布作品的細膩質感與台灣傳統婚嫁、入厝文化故事。

---

## 網站特色與功能

- **台灣當代工藝・溫潤紙感美學**：結合 `Noto Serif TC`（思源宋體）、`Noto Sans TC`（思源黑體）與雜誌數字字體 `Fraunces`，搭配宣紙毛玻璃導覽列與直書印記，營造如工藝選物誌般的沉靜閱讀體驗。
- **美術館圖錄式作品相簿**：
  - 支援五大主題分類即時篩選（全部作品、經典帶路雞、幸福成雙、婚嫁祝福、新居祝福）。
  - 不對稱錯落雙欄排版，搭配 `No. 01` 編號與極簡分類標籤。
  - 內建原生 `<dialog>` 照片放大燈箱（Lightbox），顯示作品頁碼，支援滑鼠點擊與鍵盤左右方向鍵（`←` / `→`）切換瀏覽。
- **台灣帶路雞文化百科**：以 `1px` 細織格線與大型編號手風琴（`01`～`06`）整理帶路雞的由來、花籃配件象徵、迎娶與入厝流程，以及日常擺放建議。
- **精品選物風格導購與聯絡目錄**：統一收斂蝦皮、露天、LINE、Facebook、Instagram 為單色細線圖示與溫潤卡片，維持整站一致的高雅視覺。
- **單檔零相依 & 完整響應式（RWD）**：所有作品照片、Logo 與互動程式碼均內嵌於 `index.html`，完美適配桌機、平板與手機（附帶行動端固定快速導覽列），並支援無障礙鍵盤導覽與減少動態偏好（`prefers-reduced-motion`）。

---

## 專案目錄結構

```text
.
├── index.html   # 網站主頁面（完整內嵌 HTML、CSS、JavaScript 與所有壓縮作品照片）
├── DESIGN.md    # 品牌 UI 設計系統規範（配色、字體、版面與元件原則）
└── README.md    # 專案說明文件
```

---

## 公開網站與部署

本網站透過 **GitHub Pages** 自動發布：
- **公開網址**：https://pdauser123-art.github.io/leaderhappy/
- **部署分支**：`main` 分支根目錄（`/ (root)`）

---

## 購買與官方社群連結

- **蝦皮賣場**：[前往蝦皮賣場挑選](https://tw.shp.ee/VqzCrw7q)
- **露天拍賣**：[前往露天賣場挑選](https://www.ruten.com.tw/store/pdauser123/)
- **LINE 官方帳號**：[點此加入好友洽詢](https://line.me/R/ti/p/%40ykb4433b)（`@ykb4433b`）
- **Facebook 粉絲專頁**：[幸福帶路雞 Facebook](https://www.facebook.com/leaderhappy?locale=zh_TW)
- **Instagram**：[@leaderhappy](https://www.instagram.com/leaderhappy/)

---

## 版權聲明

© 2026 幸福帶路雞 (leaderhappy). All Rights Reserved.  
網站內所有文字故事與帶路雞作品攝影均為品牌所有，請勿任意轉載或作為商業用途。
