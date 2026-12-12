# 專案進度紀錄

- 更新日期：2026/12/12

## 專案目標

建立企業級可驗證的 Text-to-SQL 產品流程，能將自然語言需求轉換為可追溯、可稽核且可重現的 SQL 結果。

- Repository：https://github.com/willy50414z/cpea

## 任務列表

- [x] 自製初版查詢流程
- [x] 建立 Data Dictionary 與 View 規劃
- [x] 使用 Vector Search 篩選候選 View
- [x] 使用 LLM逐一比對需求與 View欄位
- [x] 建立 SQL Plan並組成 SQL
- [x] 通過36個 Text-to-SQL test cases
- [ ] 評估 Wren AI 與自製 Semantic Layer整合方式
- [ ] 重新規劃企業級 Text-to-SQL流程
- [ ] 建立可驗證的企業級商品輸出資料與稽核證據
- [ ] 補齊更多查詢、指標與回歸測試案例

## 目前進度與後續

1. 已完成初版自製流程：以 Vector Search從 Data Dictionary篩選相關 View，再由 LLM逐個比對需求與欄位，決定 View並產生 SQL Plan，最後組成可執行 SQL。
2. 初版流程已通過36個 test cases，可作為後續方案比較與回歸基準。
3. 下一階段改採 Wren AI與自製 Semantic Layer重新規劃流程，以改善語意對齊、欄位與指標定義一致性，以及查詢可追溯性。
4. 最終目標是不只產出 SQL，也要產出可驗證、可稽核的企業級商品數據與證據。

## 進度 log

- 2026/12/12：完成初版自製 Text-to-SQL流程；可由自然語言需求經 Data Dictionary/Vector Search選出 View，再由 LLM篩選欄位、決定 View、建立 SQL Plan並組成 SQL。36個 test cases已通過。決定改用 Wren AI與自製 Semantic Layer重新規劃企業級流程，並將可驗證數據與稽核證據納入交付範圍。

## 技術紀錄

### 初版查詢流程

1.整理 Views並建立 Data Dictionary。
2.使用向量搜尋由需求篩選候選 View。
3.由 LLM逐一比對需求與 View欄位。
4.決定相關 View與欄位。
5.組織 SQL Plan。
6.組成 SQL並執行驗證。

### 資料與知識準備

- 資料清洗：拉高資訊密度、清除時間戳、格式亂碼與贅字。
- 語意完整性：代名詞還原，例如將「它」「這個」轉換為明確對象；對段落標註討論標的與對象。
- 初步分塊：依標題、tag或feature整理chunk。
- Metadata：保留時間與出處等資訊。

### RAG與檢索流程

- Indexing：將文字、向量與metadata儲存至資料庫。
- Hybrid Search：結合關鍵字搜尋與向量搜尋。
- Reranking：排序candidate並選擇前N項。
- Generation：將user/system prompt與候選資料或metadata交由model產出結果。

## 工具評估

| 工具 | 核心定位與角色 | 擅長什麼 | 使用取捨 |
|---|---|---|---|
| Vanna | Text-to-SQL專用 RAG框架，以 DDL、商業文件與Question-SQL範例建立知識庫。 | 上手快，適合快速建立可對話的查數原型與迭代修正。 | 對流程有一定封裝；複雜狀態或多路決策可能不如自行控管透明。 |
| Wren AI | 語意層導向的 Text-to-SQL方案，強調模型關聯、指標與商業口徑。 | 解決詞義、JOIN與語意對齊問題，適合指標與關聯定義明確的BI場景。 | 前期需建立語意模型、關聯與規則。 |
| MindSQL | 輕量Python Text-to-SQL RAG套件，整合資料庫連線、向量知識庫與LLM呼叫。 | 適合接入既有Python服務並快速提供查詢能力。 | 生態與社群相對輕量，特殊方言或複雜流程需自行補齊。 |
| LlamaIndex | 通用資料檢索與查詢引擎框架，支援NLSQL與SQL Table Retrieval。 | 可統整SQL查詢、表格檢索與非結構化文件。 | 偏資料檢索與管線組裝，不是純單點Text-to-SQL產品。 |
