---
name: handdown-field-report
description: Use when consolidating raw handdown field-test evaluations into anonymized per-batch reports and an overview index ("寫實測報告", "更新實測報告", "整理實測報告"), or optionally organizing/archiving raw evaluation cards on Heptabase ("整理實測卡片", "整理 Heptabase 卡片", "封存卡片").
---

# handdown Field Report

## Overview

Standardizes how raw local-model evaluations collected during real project work are deduplicated, anonymized into per-evaluation reports under `docs/reports/field/`, and distilled into `docs/reports/field/README.md` (with optional bilingual English sync, benchmark exports, and optional Heptabase card management).

## Scope (Read First)

- `handdown` was called `llm-bridge` up to `v0.10.0`. Older notes or reports from then say `llm-bridge 版本`: accept them as they are and do not rewrite historical files. New reports use `handdown 版本` and `handdown` in the overview title.
- Use this workflow for ordinary project work delegated by a cloud agent.
- Route controlled comparisons to `handdown-comparison-report`, even on real projects:
  - Cloud-only vs. delegation belongs in `docs/reports/ab-experiment/`.
  - Scripted local model, engine, or quantization trials belong in `docs/reports/model-comparison/`.
  - Exclude both from field cards, counts, and savings estimates.

## Source Adapters (Pluggable Inputs)

Pick the input adapter based on where your raw evaluation notes live:

| Source | Adapter Reference | When to Use |
| --- | --- | --- |
| **Local Markdown** (Default) | [references/sources/local-markdown.md](./references/sources/local-markdown.md) | Raw reports live in `<project>/handdown-report/*.md` or `<project>/llm-bridge-report/*.md` (recommended default; requires no external PKM tools). |
| **Heptabase** (Optional) | [references/sources/heptabase.md](./references/sources/heptabase.md) | Heptabase MCP is active and your Space Instructions specify a field-report whiteboard, or the user explicitly asks to organize/archive Heptabase cards. |

If the user has Heptabase MCP enabled AND their Space Instructions configure a raw field-report whiteboard, follow [references/sources/heptabase.md](./references/sources/heptabase.md). Otherwise, start with [references/sources/local-markdown.md](./references/sources/local-markdown.md).

## Target Layout & Conventions

| Item | Value |
| --- | --- |
| Original Reports Directory | `docs/reports/field/` (or your project's chosen field-report directory) |
| Overview File | `docs/reports/field/README.md` |
| Report Filename | `docs/reports/field/YYYY-MM-DD-<version>-<stack-slug>.md` (append `-2` on collision) |
| Hardware Profiles File | `docs/reports/hardware-profiles.md` (when publishing in `handdown` or a shared benchmark repo) |
| English Mirror (Official `handdown` PRs) | `docs/reports/en/field/` (same basename, including `README.md`) and `docs/reports/en/hardware-profiles.md` |
| Machine / Engine / Model Codes | Reuse matching codes from `docs/reports/hardware-profiles.md` if present; otherwise use concise descriptive slugs (`<os>-<gpu>`, engine, model + quantization + `n_ctx`). Keep genuine unknowns as `—`. (In `handdown`'s archive, only legacy cards dated before `2026-12-07` lacking both codes may inherit `strata` / `flash-next-iq3s`.) |

Exact templates, anonymization rules, the token-savings formula, and the 6 task types live in [references/templates.md](./references/templates.md).

## Optional Workflow: Organize Raw PKM Notes / Cards

If your raw notes are on Heptabase and have not yet been formatted via `handdown-collect-report`, follow **Optional Cleanup** in [references/sources/heptabase.md](./references/sources/heptabase.md) first, then continue to **Core Workflow** below.

## Core Workflow: Write & Update Field Reports ("寫實測報告" / "更新實測報告")

> **Translation-only requests**: Work solely from existing anonymized reports on disk. Skip source access and archival. Add or refresh the corresponding English pages and links, then follow validation steps below. Never count a translation as a new batch.

1. **Discover unrecorded evaluations**:
   - Follow the active source adapter ([local-markdown.md](./references/sources/local-markdown.md) or [heptabase.md](./references/sources/heptabase.md)) to locate raw evaluations not yet referenced in published reports (`<!-- recorded-task-ids: ... -->` or `<!-- heptabase-card-id: <uuid> -->`).
   - Run the duplicate check against existing published reports (date, task count, wall time, `+lines`) so re-exported legacy batches are not double-counted.
2. **Anonymize & Filter to FACTS ONLY** (mandatory for public `docs/reports/`):
   - **Record Cloud & Inference Host**: Include `雲端環境` (`<Client> / <Model>`), `推論機` (inference host only), `引擎` (supports `engineA → engineB` when a batch spans an upgrade), and `模型` (with `reasoning: <effort>`).
   - **De-identify & Strip Noise**: Replace real project/product names with a skill-tree tech stack label (e.g., `Rust / Tauri / Svelte 桌面應用`); replace proprietary file paths, symbol names, or design node IDs with generic module roles and failure-mode categories. **Never** include IP addresses, ports, `base_url`, local binary/disk paths, git commit hashes, internal MR/PR URLs, OS Build/driver numbers, or `HH:MM` timestamps.
   - **Never use raw note titles as titles/filenames**: Name the file `YYYY-MM-DD-<version>-<stack-slug>.md` (use test date if recorded, else today's date; append `-2` if taken) and H1 `# <版本>｜<技能樹／技術棧> 實測`. Store provenance ONLY in `<!-- recorded-task-ids: ... -->` (or `<!-- heptabase-card-id: <uuid> -->` for Heptabase).
   - **Compute Token Estimate uniformly**: Apply `15 output tokens / retained +line` per [references/templates.md](./references/templates.md), keeping native `status` separate from final delivery outcome (`獨立成功`, `協作成功`, `部分完成`, `完全失敗`) and recording observed failure causes factually. Count verified `獨立成功` and `協作成功` retained `+lines` (exclude `部分完成`), report `—` or `無法可靠拆分` if unattributable (never `0` for unknown), and never subtract an unsplit mixed-work session total to claim net savings.
   - **Zero prescriptions**: Omit `建議`, `優化點`, `後續行動`, and rewrite or drop any prescriptive wording (`建議`, `應該`, `可以改進`, `最好`, `未來可`).
3. **Write per-batch report (`docs/reports/field/YYYY-MM-DD-<version>-<stack-slug>.md`)**:
   - Use the **Per-Card Report File Template** in [references/templates.md](./references/templates.md) (`—` for missing cells; never invent numbers).
   - Sync any new or updated machine, engine, or model profile into `docs/reports/hardware-profiles.md` (and your source hardware card if using Heptabase), omitting IP/port or local disk paths.
   - **Bilingual mirror**:
     - Required for official `handdown` contributions: create or refresh the full English counterpart under `docs/reports/en/field/` from the anonymized report per [references/templates.md](./references/templates.md), keeping hidden provenance IDs (`recorded-task-ids`, `heptabase-card-id`) only in the original, and add reciprocal language links.
     - Optional for private/standalone community repositories: single-language reports (`EN` or `ZH-TW`) are valid.
4. **Update the Overview (`docs/reports/field/README.md`)**:
   - Recompute `## 一眼看懂效益（At a Glance）` across all reports in `docs/reports/field/`, showing overall totals AND per-engine breakdown whenever multiple engines exist.
   - Show **both pass rates** (definitions in [references/templates.md](./references/templates.md)), overall and per engine:
     - `獨立通過率` (native `success`)
     - `協作通過率` (`獨立成功` + `協作成功`), summed from each report's `交付與保留產出摘要`.
     - *(Official `handdown` repository historical rule)*: The 12 legacy reports without that table (`old`, and `v0.1.0`–`v0.7.0` written up to `2026-12-13`) count as **94/94** (`strata` 48/48, `basalt` 46/46), judged retrospectively once on `2026-12-15`; identify them by the missing summary table + 48/46 totals and mark them `†` in the table so they are never double-counted. Skip this rule in external/community repositories that start fresh.
   - Update `## 整體效益` and `## 已知缺點`: **max 4 bullets each, 1 line (≤ 45 Chinese chars) per bullet**, bold takeaway first—no raw titles, no file paths, no suggestions.
   - Keep the seven columns in `## 歷次實測報告`: date (`YYYY-MM-DD`, `YYYY-MM-DD–DD`, or `未記錄`), version (`vX.Y.Z` or `Old`), relative report link, cloud client/model, `machine / engine / model`, `協作通過率` (`獨立+協作/total`, plus `†` if retrospective in `handdown`), and an anonymized finding. Separate multiple engine or model codes with commas and avoid literal pipes within cells.
   - Never compare or merge numbers across engines in `At a Glance` prose as if they were one setup; keep engine differences explicit.
   - When publishing bilingual docs, refresh `docs/reports/en/field/README.md` (with identical coverage, findings, limitations, and caveats) and `docs/reports/en/hardware-profiles.md`.
5. **Sync public headline & English benchmarks (when publishing in `handdown` or a repo using them)**:
   - Update the results table and lead sentence (batches, latest version, both pass rates, lines written, cache hit rate) in both `README.md` and `README.zh-TW.md`, verifying the caveats below still hold.
   - Sync `docs/benchmarks/real-world.md` (linking to `../reports/en/field/<filename>.md`, keeping native passes separate from verified deliveries and preserving retrospective markers), reconcile totals in `docs/benchmarks.md` and `docs/benchmarks/methodology.md`, and review `docs/benchmarks/failure-analysis.md` for new cases or fixes.
6. **Validate from repository root (when applicable)**:
   - Mirror hardware profile changes in `docs/benchmarks/hardware.md` and `docs/benchmarks/data/hardware.json`.
   - When `scripts/export_benchmarks.py` exists: run `python scripts/export_benchmarks.py`, `python scripts/export_benchmarks.py --check`, and `python -m unittest discover -s scripts` (confirming `test_report_translations.py` passes if bilingual).
   - Verify `docs/benchmarks/data/field-tests.json` against the original reports (native passes, retrospective evidence, assisted counts, delivery without native pass) while keeping JSON source paths tied to originals.
   - When `website/` exists and reports or navigation changed, run `npm --prefix website run verify`.

## Red Flags (Do Not Do)

- Hardcoding personal Heptabase whiteboard UUIDs or personal machine names/specs inside skill files (store PKM config in Space Instructions).
- Leaking real project/product names, internal domains/MR URLs, design node IDs, local binary/disk paths, IP/port, or recognizable file/symbol paths into `docs/reports/`.
- Using raw note titles (`Old-1`, `v0.1.1 -1`) in report filenames, H1 titles, or overview link text.
- Exceeding 4 bullets or 1 line per bullet in `docs/reports/field/README.md` (`整體效益` / `已知缺點`).
- Treating a hardware reference table/card as an evaluation batch, or copying `建議` bullets into public `docs/reports/`.
- Inventing hardware/engine/model/token figures not present in source notes or `hardware-profiles.md`.
- Putting an engine or model back into the machine row of `hardware-profiles.md`.
- Showing `協作通過率` without `獨立通過率` beside it, or wording it as what the local model finished on its own.
- Adding a controlled comparison (`ab-experiment` / `model-comparison`) to `docs/reports/field/` or its `At a Glance` numbers.
