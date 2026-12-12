# 本地 LLM 與 Coding Agent 推論

整理日期：2026-12-12。設備見 [02-home-lab.md](02-home-lab.md)。

## 目標與環境

- 在 RX 7800 XT 16 GB 主機執行本地 Coding Agent，目標為 64K／128K 長上下文並可同時跑兩個任務。
- 主要推論後端是 Strata（ROCm gfx110x）與 Ollama（曾回報使用 0.33.3 ROCm）。
- 過去比較過 27B 級模型的 IQ4、IQ3_S、UD-IQ4_XS，也在評估 Qwen4-35B-A3B 與 Qwen3.8 Flash Next 的 UD-IQ4_XS 版本。
- 常用目標工作負載以 context 64K、input 約 48K、output 約 2K 表示。曾測試的 Strata 設定包括 `resident_budget_gib=85`、`spec=3` 與 `kv_resident=65536`。實際生效設定隨版本和啟動方式確認。

## 本人回報的歷史量測

| 條件 | 回報結果 |
| --- | --- |
| Strata、qwen3.8-27b:iq4，較短上下文 | Prefill 200+ tok/s，decode 約 15–17 tok/s |
| 同系列早期 32K–128K 長上下文測試 | Prefill 約 80–200 tok/s，decode 約 2–9 tok/s |
| 後續 UD-IQ4_XS 自測 | 曾回報 prefill 約 1,500 tok/s、decode 約 45 tok/s。完整版本、模型檔和有效 prompt 長度尚待補。 |
| 另外回報的 128K 量測 | Prefill 約 1,300–1,500 tok/s，decode 約 80–130 tok/s。與社群排行比較時曾使用這組數字，完整條件待補。 |

各列來自不同測試階段。若要推導升級幅度或雙任務吞吐，先取得同版本、同模型與同輸入長度的對照。建議保留引擎版、精確模型檔、量化、實際 token 數、KV 設定、是否命中快取、並行數、prefill／decode 和端到端耗時。

## 升級評估偏好

先找能讓目標工作負載提升至少 50% 的低成本選項，二手卡也在範圍內。評估同時看單卡 VRAM、模型與 KV 佔用、長上下文 decode，以及兩個任務併行的實測。目前的 128K 雙任務穩定性與各候選顯卡的實際幅度仍待同條件驗證。
