# Christmas Art Wall — 必須同步發布 Firestore Rules

## 為何必須更新

網站（index.html）已新增：

1. 學生作品署名強制格式 `101JEFF`：**3 個數字 + 1–17 個英文字母**，不允許空白，儲存為大寫。
2. 新作品使用 `serverTimestamp()` 儲存 Firebase 伺服器確認的上傳時間；教師後台顯示 **Asia/Taipei** 時間，舊作品沿用原本 `createdAt` 作參考。
3. 學生創作時段預設為 **Asia/Taipei 週一至週五 08:00（含）至 16:00（不含）**。
4. 教師後台可將 `drawingOverride` 設為 `auto`（按課表）、`open`（強制開放）或 `closed`（強制關閉），並透過 Firebase 即時同步。

**注意：GitHub Pages 部署 HTML 不會自動更新 Firestore Rules。**

## 正式部署（務必完成）

1. 開啟 [Firebase Console → Firestore → Rules](https://console.firebase.google.com/project/paiyun-christmas-art-wal/firestore/databases/-default-/security/rules)。
2. 開啟同一個 GitHub 目錄下的 [firestore.rules](./firestore.rules)。
3. 複製該檔案**全部內容**，完整取代 Firebase Rules 編輯器內的舊規則。
4. 點 **Publish** 發布。
5. 在 Firebase Rules Simulator / 實際學生裝置測試下列案例。

**發布前請勿讓全班使用新版送出功能**：舊規則不允許新版 `submittedAt` 欄位，導致新作品出現 `permission-denied`。而且前端的時間限制本身不能防止裝置時間被調整，必須由新規則使用 Firebase `request.time` 才能正式保護。

## 建議驗收

- 週一 07:59 臺北時間：不能提交。
- 週一 08:00–15:59 臺北時間：可以提交。
- 週一 16:00 起：不能提交。
- 週六、週日任何時間：不能提交。
- 教師後台選擇「強制開放」：課外時段可提交。
- 教師後台選擇「強制關閉」：任何時間都不可提交。
- 教師切回「按課表」：立即恢復平日時間限制。
- `101JEFF` 可以提交；缺班級、班級不是三碼或只填數字皆不能提交。
- 教師待審核與已上牆清單都顯示臺北時間；新作品使用伺服器時間。
- 教師後台仍只能由指定已驗證 Google 帳號管理。

## 其他提醒

班級與英文姓名是**署名規範，不是真正的身分驗證**；學生仍可能冒用別人的班級／姓名。若曾發生不雅畫面，建議在活動期間切換成「教師審核後放行」。舊版已上牆的作品不會自動移除，教師需自行下架不適當作品。

手動「強制開放」會持續有效，直到教師改回「按課表」或「強制關閉」。
