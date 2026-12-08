# 練習投資｜台股模擬交易 PWA

## 目前包含
- 可安裝到 iPhone 主畫面的 PWA 網頁 App 外殼
- 原本的台股模擬交易功能（初始虛擬資金 NT$500,000）
- Web App manifest、圖示、Service Worker 離線快取
- 交易紀錄與持倉使用瀏覽器本機儲存

## 重要限制
1. PWA 必須部署在 HTTPS 網址（或 localhost）才能正常安裝及使用 Service Worker。直接從「檔案」開啟 HTML 不等同正式安裝。
2. 本版本不是 App Store 原生 App，也沒有真正的 iOS 桌面小工具。
3. 真正的 iPhone 桌面小工具需另做 SwiftUI + WidgetKit 原生 App/Widget Extension，並處理 PWA 與原生元件間的資料同步。PWA 的 localStorage 不會自動提供給 iOS Widget。
4. 行情依賴公開來源可用性，資料為最新可取得日行情，並非盤中即時行情。
5. 模擬交易為教學用途，不是真實券商委託。

## 部署與安裝
將整個資料夾內容部署到支援 HTTPS 的靜態網站主機，不能只上傳 index.html；manifest、sw.js、icons 必須保留相對路徑。
部署後，在 iPhone Safari 開啟網站網址：
1. 點分享按鈕。
2. 選「加入主畫面」。
3. 開啟「以網頁 App 方式打開」（若有顯示）。
4. 點「加入」。

iOS 版本不同時，選單文字可能略有差異。
Trigger GitHub Pages deployment
