# 資深軟體工程師｜企業 AI 應用與雲端平台

[姓名] · [Email] · [電話] · [LinkedIn] · [GitHub／作品集]

**履歷草稿整理日期：2026-12-12**

## 職涯定位與專業摘要

約 9 年企業系統開發與整合經驗，涵蓋銀行核心周邊、電商微服務、雲端平台及自動化交付。具備 Java／Python／C#／.NET 後端開發、Spring 生態系、微服務效能優化、Redis 並發控制、CI／CD 建置及跨團隊需求協作能力。

除了既有企業系統經驗，也持續開發企業 AI 應用與平台工作流，包括 AI Agent、Text-to-SQL、向量檢索、結構化輸出、雲端事件分析及 AI 輔助 E2E 測試。能將業務需求拆解為可驗證、可觀測、可交付的技術方案，並結合人工審查及自動化流程降低交付風險。

- 目標職務：Full-stack Engineer、Backend Engineer、Frontend Engineer、Enterprise AI Application／Platform Engineer。
- 未來方向：以企業系統工程背景銜接生成式 AI 應用與雲端平台，發展可靠的 AI Agent 工作流、企業知識檔案與資料查詢、模型評測及人機協作交付平台。
- 求職薪資目標：私人目標為年薪至少 NT$150 萬；視職務定位、技術深度、工作範圍及公司規模調整。

## 核心技能

### 生成式 AI 應用

- LLM 串接、Prompt 設計、AI Agent Workflow、工具整合、結構化輸出
- 向量檢索、Text-to-SQL、查詢規劃、模型評測、人工審查
- Azure AI Foundry 模型評估、Agent 與既有系統整合

### 雲端與平台工程

- GCP：Cloud Run、Cloud Logging、Log Router／Pub/Sub
- AWS 系統整合、Docker／Docker Compose、Jenkins Pipeline
- GitHub Actions、GitLab CI／CD、Git、Notion、Slack、Google Sheets 自動化整合
- Playwright E2E、自動化測試、Line／Branch Coverage 報告

### 後端、資料與架構

- Java、Python、C#／.NET、Spring WebFlux、Spring JPA、Hibernate／EntityManager
- gRPC、REST API、微服務遷移、Redis Lua、Redis 快取、SKU 層級鎖
- MySQL、PostgreSQL、OpenSearch、資料庫整合、日誌監控與報表
- 需求分析、系統分析、交易效能測試、回歸測試、資安驗證協作

### 團隊與交付

- 帶領 5 人開發團隊、分工規劃、Code Review、新人指導及上線值班
- 跨團隊架構討論、服務介接、廠商規格分派與進度追蹤
- 建置與部署流程、自動化過版、變更單與工作日誌彙整

## 精選 AI 與平台專案

### AI Agent 事件分析與修復｜雲端告警至人工審查 PR
[Repository]()
- 使用 GCP Cloud Logging／Log Router 與 Pub/Sub 接收 Cloud Run 錯誤事件，建立從告警到修復建議的事件驅動工作流。
- 使用者觸發修復後，依服務設定及部署 commit SHA 建立臨時 Git worktree，讓本地 Agent 分析對應版本程式碼並產出修補。
- 修補後建立 PR；流程執行單元測試、格式與 lint 檢查及 Docker build，由人工審查後合併。
- 串接 GitHub Actions 執行建置與 Cloud Run 部署，回報部署及 E2E 測試結果。

**相關能力：** GCP、Pub/Sub、Git、GitHub Actions、Docker、Agent 工具整合、人工審查、可觀測性。

### Text-to-SQL｜向量檢索、結構化查詢規劃與模型評測
[Repository](https://github.com/willy50414z/cpea)
- 將自然語言需求拆為單一 View 的查詢工作流。
- 使用向量檢索找出候選 View，由 LLM 選擇欄位並產出結構化查詢計畫，再依欄位角色、資料粒度及允許的聚合規則組合 SELECT SQL。
- 建立題庫進行零售查詢驗證：題庫涵蓋 **7 個 View、395 題**；抽選 **16 個案例，各執行 3 輪**，該批測試全數通過。

**相關能力：** Text-to-SQL、向量檢索、Prompt 設計、結構化輸出、查詢驗證、模型評測。

### AI 輔助探索與 E2E 測試｜需求至測試報告
[Repository](https://github.com/willy50414z/quae)
- 以規格與專案目標引導本地 Agent 使用 Playwright CLI 探索網站。
- 將有疑義或需判斷的操作交由使用者確認，再產出功能清單、測試案例及執行流程。
- 使用 Docker Compose 建立隔離測試環境，執行 Playwright E2E 並產出包含 Line／Branch Coverage 的測試報告。

**相關能力：** Playwright、Docker Compose、Agent 協作、測試規劃、探索式測試、測試報告。

## 工作經歷

### Shoalter Technology Ltd.（HKTV Group）｜Analyst Programmer

**2022/05–2026/03｜香港／電商與供應鏈系統**

- 負責 Hybris／HKTVmall 購物車、訂單與地址模組的微服務遷移及開發。
- 針對商品查詢重複觸發庫存讀取的問題，實作 gRPC 快取及以 Trace ID／Span ID 關聯的跨服務 Redis 快取，使同一產品查詢 API 的跨服務呼叫次數降低約 **80%**。
- 負責 IIDS／IIMS 庫存系統，以 Spring WebFlux 實作非阻塞流程，設計 SKU 層級鎖並使用 Redis Lua 合併讀寫，降低併發情境下的競爭與重複處理。
- 設計購物車 Redis Lua 原子操作，處理跨應用節點併發建立多個購物車的問題。
- 運用 Spring JPA EntityManager 的請求內快取，降低同一訂單代碼在單次請求中的重複資料庫查詢。
- 記錄 SKU 鎖等待與重試資訊，使用 Python 彙整 OpenSearch 日誌並產出監控報表。
- 帶領 **5 人**開發團隊，負責分工、Code Review、新人指導、上線值班及跨團隊架構與服務介接討論。
- 使用 AWS 串接 GitLab、Notion、Slack 與 Google Sheets，自動更新工作進度並支援變更單建立及日誌彙整。

**技術：** Java、Spring WebFlux、Spring JPA、gRPC、Redis Lua、OpenSearch、Python、GitLab、AWS。

### 中國信託商業銀行｜軟體設計師

**2017/05–2022/04｜金融應用與銀行作業系統**

- 負責徵授信、催收及代收等銀行系統的需求分析、開發、維護及使用者支援。
- 使用 Jenkins Pipeline 與 CMD 腳本建立建置、測試、打包及部署流程，協助科內約 **8 套系統**導入 Git 及自動化過版。
- 參與銀企直連（BCIC）的 Java 開發並兼任系統分析，撰寫規格、分派廠商工作及協調實作。
- 執行交易效能與回歸測試，配合上線資安驗證及缺失修正。
- 參與 FXML 系統升級及周邊系統測試協調。
- 參與 RPA 導入，串接公開商業資料查詢、行內關係人確認及報表產出流程，減少人工重複作業。

**技術：** Java、C#／.NET、Jenkins、Git、CMD 腳本、RPA、系統分析、交易與回歸測試。

## 未來發展方向

### 短期：企業 AI 應用工程

- 以 Java、Python、.NET 及既有企業資料整合經驗開發可控、可稽核的 AI 應用。
- 建立從需求、資料檢索、工具呼叫、結構化輸出到人工審查的端到端 Agent 流程。
- 持續發展 Text-to-SQL、向量檢索、模型評測、失敗案例分析與版本化規則。

### 中期：雲端 AI 平台與可觀測性

- 建立 GCP／AWS 上的 AI 服務基礎：API、佇列、工作流、金鑰與部署管理。
- 強化事件追蹤、模型品質監控、查詢結果驗證、成本控管及安全性。
- 結合 CI／CD、Docker、測試與部署流程，打造可持續交付的 AI 平台。

### 長期：工程平台與全端產品

- 往 Full-stack 或 Platform Engineer 發展，串接前端、API、資料、雲端及 AI 服務。
- 擴大團隊技術治理與架構決策範圍，持續以可量化的效能、可靠度及交付效率改善企業流程。

## 學歷與證照

- **淡江大學｜國際企業學系，學士**（2012/09–2016/06）
- **AWS Certified Solutions Architect – Associate**（2021/12/03 取得）
  - 證照現行效期待補驗；履歷提供前請確認 AWS 證照狀態。

## 待補資訊

為提高履歷說服力，建議補充以下資訊：

- 姓名、聯絡方式、LinkedIn、GitHub／作品集及可公開展示的專案連結。
- AI 專案中的實際技術棧、部署環境、團隊角色及可公開成果數據。
- 產品查詢 API 的基準呼叫次數、改善前後延遲及測試環境，以便精確描述「約 80%」。
- 前端開發的框架、功能模組、畫面與效能／可用性成果。
- EntityManager 請求內快取或 Redis SKU 鎖的改善數據。
- 是否仍希望年薪至少 NT$150 萬及可接受的職務／地點／遠端條件。

## 作品與補充資料

- [enterprise-ai-platform-resume.md](https://chatgpt.com/library?file_id=libfile_97dc99c46e308191acb712bd1ddc478a&account_id=personal)
- [QA Discovery](04-qa-discovery.md)
- [事件分析](05-incident-manager.md)
- [E2E 交付](06-e2e-delivery.md)
- [Text-to-SQL](07-text-to-sql.md)
