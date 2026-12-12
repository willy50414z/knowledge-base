RAG
	整理views建立data directionary
	建立測試題庫
| 工具 | 核心定位與角色 | 擅長什麼 | 學習/使用上的取捨 |
|---|---|---|---|
| Vanna | Text-to-SQL 專用 RAG 框架（把 DDL、商業文件、Question-SQL 範例存進知識庫，查詢時檢索後生 SQL，並提供 Agent/應用層元件）。 | 上手快、圍繞「Schema + 業務規則 + 範例 SQL」的檢索增強很直覺，適合快速做出可對話的查數原型與迭代修正。 | 框架本身對流程有一定封裝；若你要精細控制每一步狀態或複雜多路決策，有時會覺得不如自己用狀態機寫得透明。 |
| WrenAI | 語意層（Semantic Layer）導向的 Text-to-SQL 方案，強調先定義模型關聯、指標與商業口徑，再讓查詢引擎/Agent 展開成 SQL。 | 解決「同一個詞在不同表/不同人嘴裡意思不同、JOIN 容易亂猜」的語意對齊問題，特別適合指標與關聯定義明確的 BI/分析場景。 | 事前需要花心力建模（定義模型、關聯與語意規則），前期建置成本比純丟 DDL 高一點。 |
| MindSQL | 輕量 Python Text-to-SQL RAG 套件，整合資料庫連線、向量知識庫與 LLM 呼叫來生成 SQL。 | 也是走 RAG 路線的 Python 工具包，適合想在既有 Python 服務裡快速接一組 Text-to-SQL 查詢能力的場景。 | 生態系與社群活躍度相對 Vanna 輕量，遇到特殊方言或複雜自訂流程時常要自己補外圍邏輯。 |
| LlamaIndex | 通用資料檢索與查詢引擎框架（NLSQLTableQueryEngine / SQLTableRetrieverQueryEngine 是其中一塊），適合把 SQL 表格與非結構化文件放在同一套檢索體系裡。 | 當你的系統不只是查資料庫，還需要「先挑相關資料表（Table Retrieval）」或把 SQL 查詢 + 文件/向量檢索 統整在同一個 Query Engine / Agent 時，抽象層很完整。 | 它是偏「資料檢索與管線組裝」的框架，不是只專注在 Text-to-SQL 產品功能的單點工具。 |
	
```
資料清洗
	拉高資訊密度
		清除時間戳/格式亂碼/贅字..
	確保語意完整
		代名詞還原: 它/這個....轉換成明確對象
		且在一段話加上tag，標註討論標的、對象...
	初步分塊
		看能不能將整段文字分組,加上標題/tag or feature	
		chunking
	metadata	
		時間/出處...
搜尋
	Indexing
		將文字/向量/meta data儲存到db
	Hybrid search
		關鍵字
			like %%
		抽象搜尋
			vector search
	Reranking
		排序後從candidates中選擇前n個
	生成
		將user/system prompt/n candidate data(data/meta data)交給model
		
	```
