# 工作室器材與空間預約

- **網站**：https://08050701.github.io/studio-booking/
- **管理系統**：https://08050701.github.io/studio-booking/#admin
- **資料（Google 試算表）**：https://docs.google.com/spreadsheets/d/1aZFDBkvgOkAi_d5wQPDAFU_7S1Dk8oSptxPAGwT43sw/edit
- **後端（Apps Script）**：https://script.google.com/home/projects/1LPMnRQ4OPZ5757gkUpCT0QQkAAN5XrJHsphOYoXHf2SQCi-siKMBazg9/edit

## 架構

| 部分 | 位置 | 說明 |
|---|---|---|
| 網站 | 這個 repo（GitHub Pages） | `index.html` 是整個網站；`config.js` 填後端網址 |
| 後端 | Apps Script「工作室預約 API」 | 存資料、寄信、每小時檢查逾期 |
| 資料 | 試算表「工作室預約資料」 | `Bookings` 申請、`Admins` 管理員、`Config` 設定、`Log` 紀錄 |

## 管理員

- 第一位管理員（老師）是建立後端的帳號 lu940805@gmail.com。
- 登入：到 `#admin` 輸入 Email，信箱會收到 6 位數驗證碼。
- 在「管理員名單」可以新增其他老師／助教。不在名單上的 Email 收不到驗證碼。

## 自動寄信

| 時機 | 收件人 |
|---|---|
| 學生送出申請 | 學生（確認信）＋所有管理員 |
| 核准／不核准 | 學生 |
| 歸還日 18:00 後還沒歸還 | 學生；之後每 24 小時一次，最多 7 次；第一次副本給管理員 |
| 學生上傳歸還照片 | 所有管理員 |

一般 Gmail 帳號每天最多可以寄約 100 封信。

## 修改後端程式碼

在 Apps Script 改完 `Code.gs` 後，要到 **部署 → 管理部署 → 編輯 → 版本選「新版本」→ 部署**，改動才會生效（網址不變）。

## 修改網站

直接在 GitHub 編輯 `index.html`，存檔後約 1 分鐘網站就會更新。
