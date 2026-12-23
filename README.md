# iPad 巴士到站顯示屏

畀閒置 iPad 長開嘅巴士到站顯示屏。大字顯示時鐘、鑽石山即時氣溫同下一班巴士幾多分鐘到，
巴士到站每 30 秒自動更新，氣溫每 10 分鐘自動更新，夜晚（23:00–06:00）自動調暗，畫面定時輕微移位防烙印，
並嘗試用 Wake Lock 保持螢幕長開（視乎 iOS 版本支援）。

## 點用

1. 用 iPad Safari 開 `index.html`（見下面「點樣喺 iPad 開」）。
2. 撳右下角「⚙ 設定」。
3. 輸入路線號碼（例如 `1A`、`968`、`E11`），揀方向，再揀車站，
   就會加入顯示屏。
4. 唔要嘅路線喺設定入面撳「刪除」。
5. 設定記住喺部 iPad 嘅 localStorage，每部 iPad 可以各自顯示唔同路線，
   隨時可以改，唔使改 code。
6. 想全屏長開：Safari 分享掣 →「加入主畫面」，再由主畫面圖示開啟；
   同時喺 iPad「設定 → 螢幕顯示與亮度 → 自動鎖定」揀「永不」，
   插住電長開。

## 資料來源

- 九巴／龍運：運輸署開放數據 `data.etabus.gov.hk`
- 城巴：運輸署開放數據 `rt.data.gov.hk`
- 鑽石山氣溫：香港天文台開放數據 `data.weather.gov.hk`（取用同區最近嘅黃大仙自動氣象站讀數）

唔使 API key，冇後端，單一 `index.html` 就行到。

## 點樣喺 iPad 開

呢個 repo 係 private，GitHub 唔會直接幫你 host 個網頁。幾個做法：

- **GitHub Pages**：將 repo 轉做 public 或者用支援 private Pages 嘅計劃，
  開 Pages 之後 iPad 直接開網址，最方便長開。
- **其他免費靜態 host**：將 `index.html` 上載去 Cloudflare Pages / Netlify
  等服務，攞條網址畀 iPad 開。
- **本機開檔**：將 `index.html` 傳去 iPad（AirDrop／檔案 App），用 Safari
  或者檔案預覽開；注意 localStorage 喺 file:// 之下未必記得住設定，
  長開建議用上面兩種網址方式。

## 協作

呢個 repo 係 Muse 同 Google Antigravity 嘅共同工作區：
Antigravity clone 落嚟改 code、commit、push；Muse 喺 GitHub 上面
睇 code、改 bug、開 branch／PR。
