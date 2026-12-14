# Trainlog 開發約束及擴充契約

## 原則
- 第一版新增部署月費 NT$0，未經使用者同意不得啟用付費服務或部署後端。
- 所有真實健身資料留在使用者裝置，GitHub 僅儲存程式碼。不可將備份、照片、個人資料或任何秘密 commit。
- 課表模板、排程快照、實際訓練、逐組紀錄、器材識別分開；本次修改不可更新模板。已完成資料不能因返回或重新排序消失；狀態與分析由原始紀錄推導。
- 下一版先拆分 view、domain、repository、services、tests。保留 schema 版本；升級需交易式遷移、備份及回滾測試。禁止破壞現有資料庫名稱或網站 origin。
- 先驗收六情境，後補進階功能。不要以靜態 UI 標記假裝功能完成。

## 三個預留功能（disabled by default）
原型內 `futureServices` 已定義停用的非同步介面；下列是正式版本的預定資料契約，尚未有網路實作。替換 adapter 不得影響本機核心功能。

### VideoAnalysisProvider（C02/C03）
- analyze({exerciseId, sourceType, sourceUrl, authorizedTranscriptOrUpload, consent}) -> {status, summary, cues, muscleTags, warnings, sources, reviewStatus}
- 僅合法可取得內容，無法讀取明確回報；不能下載未授權 YouTube 影片。AI 輸出先進草稿，經人工確認才更新動作。手動摘要始終可使用。

### SyncProvider（F06）
- push({deviceId, schemaVersion, changeSet, cursor}) / pull({deviceId, cursor}) -> {status, acceptedIds, conflicts, cursor}
- 未來可接 Supabase Auth/Postgres/Storage 等。資料表與物件存取需使用者隔離、RLS、安全規則。需穩定 ID、刪除 tombstone、revision、冪等操作、離線重試、衝突處理及遷移測試。不要直接整包覆寫遠端。同步停用時仍可完整操作。原型只實作本機快照，尚未建立正式同步 change log。

### AssistantProvider（D07）
- chat({selectedData, userQuestion, consent, conversationId}) -> {status, response, proposedChanges, sources}
- 透過安全後端呼叫 API，不可把 API key 放 HTML/JS 或 GitHub。資料由使用者先選擇、預覽及授權；預設不傳照片。模型只能提出課表草稿，不能直接修改訓練或資料。保留手動報告複製/匯入替代路徑。設定用量限制與停用開關。

## 後續驗收清單
1. 新使用者三入口都可開始；首次數據只建立基準。
2. 成長曲線→真實逐組報告→ChatGPT→匯入草稿，確認新舊差異後套用。
3. 課表編輯→新增動作→返回草稿→排程，不遺失草稿。
4. 執行途中增加、減少、稍後、替換、排序；不改原模板、保留已完成組數；重新開啟恢復。
5. 儲存並立即開始、僅本次、僅安排、只儲存的語義分開；重複開始不得建立重複場次。
6. 訓練完成後比較相同動作/器材/紀錄型態，助力與自體負重獨立，數據不足不臆測。
7. 真機：鎖屏休息、離線、照片、備份/還原、更新前後歷史一致。

## V0.2 更新紀錄
使用者要求：只有三個外部服務保留介接、不啟用；其餘免費可行功能繼續實作，不能因開發分期而視為取消需求。V0.2 以現有單檔與 schema 1 加欄位相容，未完成的免費細節、真機與安全驗收見 README；禁止將已建立 UI 或記憶體煙霧測試宣稱為正式完整交付。未經使用者同意不得增加費用。
