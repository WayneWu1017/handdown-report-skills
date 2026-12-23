# Model-Comparison Report Template

File: `docs/reports/model-comparison/YYYY-MM-DD-<slug>.md`. Write the original in Traditional Chinese and a complete English copy in `docs/reports/en/model-comparison/` with the same basename. Preserve code identifiers, engine settings, model names, all tables and limitations. Follow [the bilingual workflow](../SKILL.md). The English title is followed by `**English** | [繁體中文](../../model-comparison/<filename>.md)`.

```markdown
# 模型比較｜<一句話說明比較了什麼>（受控測試）

[English](../en/model-comparison/<filename>.md) | **繁體中文**

> 返回 [模型比較總覽](README.md) ｜ [報告總覽](../README.md) ｜ [機台規格對照表](../hardware-profiles.md)

這份報告不是現場協作實測（那類見 [現場實測報告](../field/README.md)），而是受控的 A/B 比較：同一批任務、同一套設定，只換 <模型 / 設定>。兩者的資料不能直接合併計算，所以這份不併入現場實測總覽的累計數字。

- **測試日期**：`YYYY-MM-DD`
- **handdown 版本**：`<handdown --version>`
- **推論機**：`<代號，見 hardware-profiles.md>`
- **引擎**：`<引擎代號，見 hardware-profiles.md>`（模型在不同引擎上跑時，每個模型各寫自己的引擎，並在限制一節說明）
- **雲端環境**：無（腳本直接透過 MCP 呼叫 `delegate_task`），所以只量地端表現。
- **比較的模型**：

| 簡稱 | 模型代號 | 名稱 | 參數量 |
| --- | --- | --- | --- |

<若大小與量化都不同，寫明「結果混合了兩個因素，無法分開歸因」。>

## 1. 測試方法
任務來源、起點、測試如何放入、驗證指令、事前驗證（標準答案通過、起點失敗）、委派參數（`reasoning`、`max_tool_calls`、`thinking_budget`）、每格次數、是否獨立重跑驗證、換模型的方式。

## 2. 任務
每個專案一張表：任務、取自（公開專案才寫 commit）、內容、難度重點。私有專案用 `專案 Y`，只寫技術棧與泛化描述。

## 3. 結果
每個專案：逐次表（任務、次、各模型結果／耗時／calls）＋ 地端用量表（平均輸出 tokens、reasoning、第一次 verify 就過、最終通過、cache 命中率）。最後一張合計表。所有彙總值由腳本算出。

## 4. 觀察
只寫表裡看得到的事實，每點對應到具體任務與數字。

## 5. 限制
至少包含：每格次數、任務描述的具體程度、有沒有雲端 agent、技術棧範圍、模型切換方式、模型大小與量化是否混在一起。

## 6. 使用建議（從這批結果推得，尚未廣泛驗證）
（可選）

## 附：其他測法（僅供對照）
（可選。另一種測法要放獨立小節，開頭寫明條件不同、不要合併計算。）
```

## Pre-publish checklist

- [ ] Confirm the script directly drove the local model. For a cloud-only control, use [cloud comparisons](./cloud-comparison.md).
- [ ] Check the English study link and hardware IDs. Compare the manually curated JSON with the source table. Record separate trial results outside the main matrix.

- [ ] Every table value traces to a saved run record; aggregates came from a script.
- [ ] First-attempt pass counted from `verify attempts`, not from final status.
- [ ] Record independent verification, any disagreement or missing check, and any test changes.
- [ ] Engine code in the header; model codes exist in `hardware-profiles.md`; names, sizes, quantization confirmed (user or the engine's model list), not guessed.
- [ ] If the engines differ between the compared models, the limitations say the result cannot be attributed to the model alone.
- [ ] Private projects anonymized; grep for the project name and its domain words returns nothing; no local paths or email.
- [ ] Not added to `docs/reports/field/`; field `At a Glance` untouched.
- [ ] Index row added to `docs/reports/model-comparison/README.md`; relative links resolve.
- [ ] Limitations section present and the conclusions are no stronger than the sample.
