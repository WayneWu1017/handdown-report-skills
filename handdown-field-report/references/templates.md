# Templates, Anonymization & Token Baseline

## 0. Fixed Taxonomies & Baseline Rules

### Fixed Task Types (`任務類型` — pick 1 per task row)

| 標籤 | 適用情境 |
| --- | --- |
| `單檔實作` | 新寫或修改單一功能模組／腳本，介面明確 |
| `跨檔整合` | 同時串接多個檔案、API route、前後端或跨層狀態 |
| `UI / 樣式` | 前端元件、CSS、版面與互動實作 |
| `補測試` | 專門撰寫或補齊單元／整合測試 |
| `重構 / 修 Bug` | 改寫既有邏輯、修正測試／編譯／邊界問題 |
| `資料 / 腳本` | 一次性資料轉換腳本、文件或設定檔產出 |

### De-Identification Mapping for public reports, benchmarks and JSON

| 原始資訊（保留於原始筆記／Heptabase 卡片） | 公開報告改寫方式 |
| --- | --- |
| 專案／產品名稱（如 `acme-notes`、`desktop-overlay`、`mini-vocab`） | 技能樹技術棧（如 `Next.js / TypeScript 全端網頁`、`Rust / Tauri / Svelte 桌面應用`、`Python / Flutter / Go 跨端應用`） |
| 具體檔案路徑與業務符號（如 `src-tauri/src/layout.rs`、`WordListView`、`resolve_work_area`） | 泛化模組角色（如 `核心排版模組（Rust）`、`列表 UI 元件`、`多螢幕工作區判斷邏輯`） |
| 原始標題或來源識別（`Old-1`、`v0.1.1 -1`、專案目錄名稱） | 不寫進檔名／標題／總覽文字；僅存於隱藏註解 `<!-- recorded-task-ids: ... -->`（或選用 `<!-- heptabase-card-id: <uuid> -->`） |
| 內網 URL、本機路徑、IP/port、Git hash、Figma node ID | 一律移除；逐條業務 bug 改寫為通用失敗模式歸類 |

### Delivery Outcomes & Token Savings Baseline (`交付分類與省 Token 統一計算口徑`)

- **交付分類（每任務擇一，與原生 `status` 分開記錄）**：
  - `獨立成功`：地端完成實作並通過必要驗證，雲端未修改程式碼。
  - `協作成功`：地端產出留存至最終通過驗證之交付（經雲端補修、補完、整合或補跑外部驗證；若雲端未改碼僅補驗，註記 `未改碼，僅補跑驗證`）。
  - `部分完成`：地端已有可用程式碼，但截至產出報告時尚屬未完成或未通過驗證（不計入等值雲端 Output）。
  - `完全失敗`：地端產出被撤銷、棄用、無法使用或遭完全重寫。
- **失敗歸因（僅於有直接證據時標註，否則寫 `未知`）**：`地端實作錯誤`、`工具上限或逾時`、`驗證環境或指令失敗`、`雲端並行修改衝突`、`既有專案問題`、`驗證覆蓋不足`、`未知`。
- **兩種通過率（總覽與 README 一律並列）**：
  - `獨立通過率`：原生 `status` 為 `success` 的任務數／委派任務數。
  - `協作通過率`：（`獨立成功` + `協作成功`）／委派任務數，即地端程式碼有進入通過驗證的最終交付。**雲端補多少都算，不代表地端能獨力完成**，註解要寫明。
- **三組行數指標（僅計 `+行數`，不計 `-行數`）**：
  - **地端累計新增**：各任務相對於初始狀態至末輪結束的累計 `+行數`（同任務續做不重複加總）。
  - **最終交付新增**：最終通過驗證交付的 `+行數`（含雲端補修與補完）。
  - **地端有效保留新增**：來自 `獨立成功` 與 `協作成功` 任務、且可歸因並留存至最終交付的 `+行數`。
- **接手指標**：保留率為有效保留新增 ÷ 地端累計新增，批次採總和相除。續做次數為同一任務的 `runs − 1`。雲端改動行只計地端末輪後至驗證交付前，雲端在委派檔案上新增或改寫的 `+行數`，同一行只算一次。接手比為雲端改動行總數 ÷（有效保留新增總數 + 雲端改動行總數）。註明比對方式、涵蓋任務數與排除項目。缺資料或分母為零填 `—`，舊卡沒有明細時不補猜。
- **粗估雲端 Output 換算基準**：`1 行有效保留新增程式碼 ≈ 15 雲端 output tokens`（含工具呼叫參數與簡短說明）。
  - **等值雲端 Output**：`地端有效保留新增行數 × 15 tokens`。
  - **實際淨節省**：`等值雲端 Output − 可獨立核對的雲端委派與接手實測 output`；若混合非委派工作而無法獨立拆分雲端成本，僅報告等值雲端 Output，淨節省填 `無法可靠拆分`。
  - **未知處理**：無法可靠取得保留行數時填 `—` 或 `無法可靠拆分`，不得直接歸零；僅在確認無任何有用地端產出留存時才記為 `0`。

---

## 1. Raw Evaluation Note Template (Private Knowledge Base / Optional Heptabase Card)

Use standard GFM Markdown tables (never box-drawing characters). Keep full project/file details in private notes (`<project>/handdown-report/*.md` or an optional Heptabase card).

```markdown
# <版本> -<編號>（<專案簡稱>）

## 測試基本資訊

- **handdown 版本**：`<vX.Y.Z | Old>`
- **測試日期**：`YYYY-MM-DD`（未記載則寫 `未記錄`）
- **測試專案**：`<專案名稱／技術棧>`
- **雲端環境**：`<Client> / <Model>`（例如 `Antigravity / Gemini 4 Hydrogen (High)`）
- **推論機**：`<推論機代號>`（只記跑地端模型的機器；不記 IP/port 或 OS Build 尾數）
- **引擎**：`<引擎代號>`（見 `docs/reports/hardware-profiles.md`；跨版時寫 `A → B`）
- **模型**：`<模型代號>`（`reasoning: <effort>`；`docs/reports/hardware-profiles.md` 沒有的模型附註名稱、量化與 `n_ctx`）

## 1. 實測任務與地端數據

| 任務 | 任務類型 | 範圍 | 結果 | 耗時 | Turns / Tool Calls | Peak Context | 地端輸出 Tokens（Reasoning） | Prompt / Cache 命中率 | 產出規模 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Task 1 | `單檔實作` | `<files>` | `success / 獨立成功` | `XmYs` | `X / Y（上限）` | `Zk` | `Ak（Bk）` | `Ck（XX%）` | `+A / -B（保留 +A）` |

### 交付與保留產出摘要

| 評估指標 | 結果 |
| --- | ---: |
| 委派任務數 | `<N>` |
| 獨立成功 | `<N>` |
| 協作成功 | `<N>` |
| 部分完成 | `<N>` |
| 完全失敗 | `<N>` |
| 最終交付成功率 | `<XX%>` |
| 地端累計新增 | `<+X 行>` |
| 最終交付新增 | `<+Y 行>` |
| 地端有效保留新增 | `<+Z 行 或 無法可靠拆分>` |
| 加權保留率 | `<XX% 或 —>` |
| 接手比 | `<XX% 或 —>` |
| 等值雲端 Output | `<約 K tokens 或 —>` |
| 實際淨節省 | `<約 M tokens 或 無法可靠拆分>` |

### 接手明細

| 任務 | 保留率 | 雲端改動行 | 續做次數 |
| --- | ---: | ---: | ---: |
| Task 1 | `<XX% 或 —>` | `<+N 或 —>` | `<N 或 —>` |

- **執行效率與預算摘要**：<單輪耗時區間、快取命中率區間、工具上限命中次數>
- **雲端接手程度與失敗歸因**：<無修改／微調／補完接線／大幅改寫，及失敗歸因統計>
- **保留行數比對方式與排除項目**：<比對方式或無法拆分原因>

## 2. 雲端 Token 消耗與節省

- **雲端實際消耗**：`<turns / uncached_in / cache_read / output 或「未提供後台計費統計」>`
- **節省估算**：`<地端有效保留新增 × 15 = 等值雲端 Output；淨節省或「無法可靠拆分」>`

## 3. 實測效益與觀察問題（事實）

### 做得好的項目

- <客觀事實>

### 遇到的問題與限制

- <客觀現象與數據>

## 4. 回饋與建議（不收錄進實測報告）

1. **<標題>**：<現象與建議，包含適合繼續委派之工作類型>
```

---

## Publishing both languages

> **Scope note**: Maintaining full bilingual pairs is mandatory when publishing into `handdown`'s official `docs/reports/`. Standalone or personal repositories may publish in a single language (`EN` or `ZH-TW`) while preserving the same metrics, tables, and anonymization rules.

Translate the entire anonymized public report, including every observation, failure, limitation, table and footnote. Omit all private card and task metadata from the English copy. Keep numbers, sign, precision, units, commands, model codes and native statuses intact. Use the same row order. Use **independent success**, **assisted success**, **partially completed** and **failed** for the four delivery outcomes. Retained output is an estimate. Preserve unknowns and distinguish gross equivalents from measured net savings.

English pages use the same basename under `docs/reports/en/field/`. After the heading insert the switch below, substituting the actual basename. The original uses the reverse link shown in the next template. Use `README.md` and `../hardware-profiles.md` for local navigation within each language. On the English index use `../../../benchmarks/real-world.md` for the analysis.

```markdown
# <version> — <stack> field report

**English** | [繁體中文](../../field/<filename>.md)

> [Field reports](README.md) · [Hardware profiles](../hardware-profiles.md)
```

## 2. Per-Card Report File Template (`docs/reports/field/YYYY-MM-DD-<version>-<stack-slug>.md`)

**Contract**:
1. Filename: `YYYY-MM-DD-<version>-<stack-slug>.md` (use test date if known, else report creation date; lowercase `old` for `Old`; append `-2`, `-3` if filename already exists).
2. De-identified: NO real project names, NO proprietary file/symbol names, NO card titles (`Old-1`, `v0.1.1 -1`).
3. Facts only: Omit Section 4 (`回饋與建議`) and strip all prescriptive wording (`建議`、`應該`、`最好`、`可以調整`).

```markdown
# <版本>｜<技能樹／技術棧> 實測

[English](../en/field/<filename>.md) | **繁體中文**

<!-- recorded-task-ids: <task_id_1>, <task_id_2> --> <!-- or <!-- heptabase-card-id: <uuid> --> when sourced from Heptabase -->

> 返回 [實測報告總覽](README.md) ｜ [機台規格對照表](../hardware-profiles.md)

- **handdown 版本**：`<版本>`
- **測試日期**：`YYYY-MM-DD`（未記載填 `未記錄`）
- **技能樹／技術棧**：`<去識別化後之技術棧，如 Rust / Tauri / Svelte 桌面應用>`
- **雲端環境**：`<Client> / <Model>`（例如 `Antigravity / Gemini 4 Hydrogen (High)`）
- **推論機**：`<推論機代號>`（只記跑地端模型的機器）
- **引擎**：`<引擎代號>`（跨版時以 `A → B` 註記任務區間）
- **模型**：`<模型代號>`（`reasoning: <effort>`）

## 1. 任務執行與地端數據

| 任務 | 任務類型 | 模組角色（已去識別化） | 結果 | 耗時 | Turns / Tool Calls | Peak Context | 地端輸出 Tokens（Reasoning） | Prompt / Cache 命中率 | 產出規模 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Task 1 | `單檔實作` | `<泛化模組角色>` | `success / 獨立成功` | `XmYs` | `X / Y（上限）` | `Zk` | `Ak（Bk）` | `Ck（XX%）` | `+A / -B（保留 +A）` |

### 交付與保留產出摘要

| 評估指標 | 結果 |
| --- | ---: |
| 委派任務數 | `<N>` |
| 獨立成功 | `<N>` |
| 協作成功 | `<N>` |
| 部分完成 | `<N>` |
| 完全失敗 | `<N>` |
| 最終交付成功率 | `<XX%>` |
| 地端累計新增 | `<+X 行>` |
| 最終交付新增 | `<+Y 行>` |
| 地端有效保留新增 | `<+Z 行 或 無法可靠拆分>` |
| 加權保留率 | `<XX% 或 —>` |
| 接手比 | `<XX% 或 —>` |
| 等值雲端 Output | `<約 K tokens 或 —>` |
| 實際淨節省 | `<約 M tokens 或 無法可靠拆分>` |

### 接手明細

| 任務 | 保留率 | 雲端改動行 | 續做次數 |
| --- | ---: | ---: | ---: |
| Task 1 | `<XX% 或 —>` | `<+N 或 —>` | `<N 或 —>` |

- **執行效率與預算摘要**：<去識別化後之耗時、快取命中率與工具上限情況>
- **雲端接手程度與失敗歸因**：<去識別化後之接手程度與失敗歸因統計>
- **保留行數比對方式與排除項目**：<去識別化後的比對方式、涵蓋數及缺漏原因>

## 2. 雲端消耗與 Token 節省實測

- **雲端消耗**：`<實測值或「未提供雲端計費統計」>`
- **地端移轉工作量**：`<獨立成功／協作成功／總任務數、吸收 turns / calls、地端累計／最終交付／有效保留 +行數>`
- **粗估雲端 Output 節省**：`<有效保留新增行數 × 15 = 等值雲端 Output；若有可核對純委派與接手成本則計算淨節省，否則註明「無法可靠拆分」>`

## 3. 實測效益與發生問題

- **已驗證有效項目**：`<去識別化後之客觀成果>`
- **實測問題與限制**：`<去識別化後之客觀錯誤、失敗歸因或異常數據>`
```

---

## 3. Overview File Template (`docs/reports/field/README.md`)

**Contract**:
- `## 一眼看懂效益（At a Glance）`: Always up-to-date 6-row KPI summary across all reports, followed by the footnote defining `協作通過率` and how lines are counted.
- `## 整體效益` & `## 已知缺點`: **Max 4 bullets each**, **1 line (≤ 45 Chinese chars) per bullet**, bold headline first. Never cite card names, file names, or suggestions.
- `## 歷次實測報告`: Link text = `<技能樹／技術棧>` (no card names, no UUIDs).

```markdown
# handdown 實測報告總覽

[English](../en/field/README.md) | **繁體中文**

[Field results in English](../../benchmarks/real-world.md)

本文件彙整 `handdown`（原名 llm-bridge）在各類技術棧實測的累積效益與已知限制（機台規格見 [hardware-profiles.md](../hardware-profiles.md)）。內容僅收錄客觀實測結果，專案資訊均已去識別化。

## 一眼看懂效益（At a Glance）

| 指標 | 累計實測結果 |
| --- | --- |
| 累計實測批次 | `<N>` 批（最新版本 `<vX.Y.Z>`；各引擎批次數） |
| 獨立通過率（原生 `success`） | 全體 `<通過>/<總數>`；分引擎列示 |
| 協作通過率（地端程式碼有進入交付） | 全體 `<獨立+協作>/<總數>`；分引擎列示 |
| 地端累計產出 | 約 `<+X>` 行程式碼與測試（吸收 `<T>`+ 次地端 tool calls） |
| 粗估移轉量（毛額） | `<~Yk tokens>`（分引擎列示；基準：`15` 雲端 output tok/行） |
| Prompt Cache 命中率 | `<XX%–YY%>`（有量測批次） |

## 整體效益

- **<精簡結論（≤ 45 字）>**

## 已知缺點

- **<精簡結論（≤ 45 字）>**

## 歷次實測報告

| 日期 | 版本 | 技術棧（報告連結） | 雲端 | 推論機 / 引擎 / 模型 | 協作通過率 | 一句話摘要 |
| --- | --- | --- | --- | --- | --- | --- |
| YYYY-MM-DD | `<版本>` | [<技能樹／技術棧>](<filename>.md) | `<Client / Model>` | `<推論機>` / `<引擎>` / `<模型>` | `<獨立+協作>/<總數>` | <一句話摘要（有資料時列保留量）> |
```
