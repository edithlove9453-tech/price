# 拍賣價格

聯盟寶物起標價格網頁。價格資料放在獨立的 Google 試算表，網頁透過 Apps Script 讀寫。

## 頁面

| 檔案 | 用途 | 誰能用 |
|---|---|---|
| `index.html` | 價格查詢頁：搜尋、分類、台幣換算天幣 | 所有人 |
| `admin.html` | 管理頁：單筆修改、新增、刪除、改匯率、從 Discord 公告整份更新 | 有管理密碼的人 |
| `config.js` | Apps Script 部署網址，兩頁共用 | — |

## 資料流

```
admin.html ──POST（帶管理密碼）──> Apps Script ──寫入──> 價格試算表
index.html ──GET ?api=price──────> Apps Script ──讀取──┘
```

## 設定

部署完 Apps Script 後，把網址填進 `config.js`：

```js
window.PRICE_API_BASE = 'https://script.google.com/macros/s/……/exec';
```

## 注意

- 這個 repo 是公開的，不要把管理密碼或任何帳號資料寫進來。
- 管理密碼只存在 Apps Script 的「指令碼屬性」（ADMIN_KEY）。管理頁的密碼只放在瀏覽器記憶體，關掉頁面就要重新輸入。
- 密碼連續錯 5 次會暫停 10 分鐘。所有修改都記在試算表的「更新紀錄」分頁。
- 直接改試算表時，查詢頁最多晚 1 分鐘才會更新；用管理頁修改會立即生效。
