# 家用伺服器與開發設備

整理日期：2026-12-12。規格以本人先前回報為準。

| 項目 | 配置 |
| --- | --- |
| 主機名稱 | agentic |
| 作業系統 | Ubuntu 24.04.5 LTS，回報的 kernel 為 6.8.0-147 |
| CPU | AMD Ryzen 7 5700X |
| 主機板 | ASUS PRIME B550M-K，PCIe 4.0 平台 |
| GPU | PowerColor Fighter Radeon RX 7800 XT，16 GB VRAM |
| RAM | 96 GB DDR4-3200，16-20-20-38 |
| 電源 | Corsair RM750x |
| 磁碟／掛載點 | 系統約 355G，/data 約 458G，/backup 約 916G。以當時回報為準，剩餘可用空間需重查。 |

## 常駐服務

- 模型推論：Ollama、Strata。
- 資料與檔案：PostgreSQL、Microsoft SQL Server、MinIO、Samba、Filebrowser。
- 維運：Uptime Kuma、Dozzle、Glances、Watchtower。
- 主要以 Docker／Docker Compose 管理，另作為本地 Agent 與隔離測試環境的執行節點。

## 設備沿革

曾短期測試 RTX 3090，已於 2026-11-14 退貨。硬體選型背景見 [03-local-llm.md](03-local-llm.md)。
