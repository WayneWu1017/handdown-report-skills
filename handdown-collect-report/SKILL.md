---
name: handdown-collect-report
description: Use when finishing coding tasks delegated through handdown (formerly llm-bridge) in any project and asked to export or summarize a field-test evaluation report into handdown-report/ ("整理這輪實測", "產出 handdown 報告", "產出 llm-bridge 報告", "匯出實測報告").
---

# handdown Collect Report (Client-Side)

## Overview

Self-contained skill for any project using `handdown`. Reads local `.handdown/tasks/` artifacts, CLI/server metadata, machine specs, and session observations to write a structured Markdown evaluation report inside `<project>/handdown-report/` without polluting git.

handdown was called llm-bridge up to v0.10.0. A project may still hold `.llm-bridge/tasks/` and `llm-bridge-report/` from then: **read both the old and the new locations, write only `handdown-report/`**, and do not move or rename the old folders.

Exact template, 6 fixed task types, and token-savings baseline live in [references/card-template.md](./references/card-template.md).

## Workflow

1. **Ensure git-ignore safety first** (before creating any report `.md`):
   - Create `<project>/handdown-report/.gitignore` containing `*`.
   - Resolve `<gitdir>` (if `<project>/.git` is a directory, use `.git`; if a worktree file, read `gitdir:`/`commondir`). Ensure `handdown-report/` is listed in `<gitdir>/info/exclude` while preserving all existing lines.
2. **Collect unrecorded tasks from `<project>/.handdown/tasks/` and `<project>/.llm-bridge/tasks/`**:
   - Scan `<project>/handdown-report/*.md` and `<project>/llm-bridge-report/*.md` for `<!-- recorded-task-ids: ... -->` to skip already-exported tasks.
   - Separate legacy `.llm-bridge/tasks/` from `.handdown/tasks/` and split batches by recorded release. Prefer the version captured during the run. Mark unconfirmed legacy releases as `llm-bridge v0.10.0 以前` and other missing versions as `—` (filename `unknown`).
   - Read `state.json`, `input.json`, and `manifest.json` (plus `snapshots/`, `messages.jsonl`, and git/session history when attribution is needed) for each unrecorded task (sorted by `created_at`). Extract `id`, `task`, `status`, `runs`, `report` (`failure`, `changed`, `verify`, `work`, `time`, `local model`), any `report-<run>.txt` beside `state.json`, `input.json` (`files`, `reasoning_effort`, `max_tool_calls`), and `manifest.json` (`entries` with `snapshot`, `final_hash`, `outside_edit`).
3. **Evaluate actual task outcomes, failure causes, and retained contributions**:
   - Treat `handdown` execution `status`, local-model contribution, and final delivery outcome as separate metrics. Never classify a task as producing zero useful output solely because its final `status` is `verify_failed`, `gave_up`, or `needs_input`.
   - Review all runs, verification outputs, manual cloud edits, and the final delivered code. `state.json` holds only the last run's `report`. `changed:` is cumulative against `snapshots/` in every run—do not sum it across runs of the same `task_id`.
   - For a continued task (`runs > 1`):
     - If the task folder has `report-<run>.txt` files (handdown builds after v0.14.0), read each one. Turns, tool calls, time, verify attempts and output tokens are per run: sum them. Take the largest peak context.
     - Without them, only the last run is known. Say that the figures cover that run alone, unless session history shows the earlier ones.
     - A run with no file (its process was killed) is missing: say so, and do not estimate it.
   - Classify each task with exactly one **交付分類**:
     - `獨立成功`: Local model completed the requested implementation and passed required verification with zero cloud code fixes.
     - `協作成功`: Useful local implementation survived into the verified final delivery after cloud fixes, completion, integration, or external verification (qualify with `未改碼，僅補跑驗證` when cloud made zero code edits).
     - `部分完成`: Useful local implementation exists at report time, but the requested delivery remains incomplete or unverified.
     - `完全失敗`: Local implementation was discarded, reverted, unusable, or replaced entirely.
   - Record the original `handdown` `status` separately. When verification fails, attribute the observed cause only with direct evidence (otherwise `未知`): `地端實作錯誤`, `工具上限或逾時`, `驗證環境或指令失敗`, `雲端並行修改衝突`, `既有專案問題`, `驗證覆蓋不足`, or `未知`.
   - If a run's report has a `failure:` line (handdown builds after v0.14.0), that line is direct evidence. Map it to the same causes, so old and new cards compare:

     | `failure:` kind | 失敗歸因 |
     | --- | --- |
     | `verify_timeout`, `verify_command_not_found` | `驗證環境或指令失敗` |
     | `tool_limit`, `time_limit`, `repeated_call`, `context_full` | `工具上限或逾時` |
     | `verify_failed` | decide from other evidence; the line alone does not show `地端實作錯誤` |
     | `model_server`, `cancelled`, `other` | `未知`, with the kind noted |

   - Measure three `+lines` metrics separately (count `+lines` only, never `-lines`; count retained `+lines` from `獨立成功` and `協作成功` toward token-equivalent output, and exclude `部分完成` from delivered savings):
     1. **地端累計新增**: Cumulative `+lines` from each task's initial `snapshots/` through its final local run.
     2. **最終交付新增**: Verified final `+lines` delivered (including cloud fixes).
     3. **地端有效保留新增**: Local-model `+lines` from `獨立成功` and `協作成功` tasks that survived into the verified final code.
   - Then derive the takeover metrics from the same comparison (no extra data collection). Count `+lines` only; write `—`, never `0`, when attribution fails; do not backfill batches exported before these metrics existed:
     1. **保留率** (per task and per batch): retained `+lines` ÷ 地端累計新增. Batch value is weighted (Σ retained ÷ Σ 地端累計新增), not an average of per-task ratios.
     2. **雲端改動行** (per task): `+lines` the cloud added or rewrote in the files that task touched, measured from the file state when the task's last local run ended (`manifest.json` `final_hash` / last snapshot) to the verified final delivery. Files no task touched (docs, README, wiring the cloud wrote on its own) are excluded: they stay in 最終交付新增 only. Count a line once when sequential tasks touch the same file.
     3. **續做次數** (per task): `runs − 1` from `state.json` (`continue_task` rounds).
     4. **接手比** (per batch): Σ 雲端改動行 ÷ (Σ 地端有效保留新增 + Σ 雲端改動行), the share of final code in delegated files that the cloud had to write. These are estimates for trend-watching; state the comparison method and exclusions as for retained lines.
   - Attribution priority when cloud or sequential tasks touched the same files:
     1. Check `manifest.json` (`final_hash`, `outside_edit`) against the final file; if unchanged after the task ended, all local `+lines` survive.
     2. If modified later by cloud or another task, compare initial `snapshots/`, subsequent tasks' `snapshots/`, `messages.jsonl` edit operations, and session edit diffs/history. Never double-count the same retained line across sequential `task_id`s touching one file.
     3. Use a conservative estimate when exact line attribution is impossible (including heavy auto-formatting), and document the comparison method and excluded files. Report unknown attribution as `—` or `無法可靠拆分`, never `0`. Only report `0` retained lines when evidence confirms no useful local output survived.
4. **Collect version, config, cloud model, inference host & cloud stats**:
   - Prefer run-time records over current settings. Use present-day CLI and model output only when the installation still matches the run. Leave unknown engine, model or host values as `—`. Never paste raw config, credentials, prompts or session logs into a report.
   - Run `handdown --version` (record release version `vX.Y.Z`; omit git commit hashes, local binary paths, and build timestamps) and `handdown config --show` (`server`, `base_url`, `model`); on a machine not yet upgraded, run the same commands under `llm-bridge`. If `<base_url>/models` is reachable, inspect exact model label and `n_ctx`. **Use `base_url` ONLY to distinguish local vs. remote inference host—do NOT write IP addresses, ports, or `base_url` into the report.**
   - Record **引擎** and **模型**: if the workspace or target repo has `docs/reports/hardware-profiles.md`, match existing codes; otherwise write descriptive codes and spell out the engine version, model name, quantization, and `n_ctx` in the card (never guess a quantization or size). If a batch switches engines mid-run (e.g. engine upgrade) or uses `delegate_task`'s `model` parameter across tasks, list all used codes in the header and mark which tasks used which.
   - Record **推論機** ONLY (do NOT record dev-machine specs unless `verify` itself hit a dev-machine bottleneck, in which case mention it in Section 3):
     - If `base_url` is loopback (`127.0.0.1` / `localhost`), local host = inference host: if `docs/reports/hardware-profiles.md` exists, reuse an existing hardware-matching slug (never invent a new machine code for OS Build updates, and omit OS Build numbers, GPU driver versions, and VRAM MiB tails unless a bug involves them). Otherwise use a concise `<os>-<gpu>` slug (e.g. `win-rtx5090`, `mac-m4max`) and note its OS family, CPU, RAM, and GPU summary.
     - If `base_url` is remote, ask the user once for the inference host profile ID/specs (record `—` for an unknown profile and describe the remote host separately if needed); do NOT document the dev laptop as the inference host.
   - Record **測試日期** as `YYYY-MM-DD` (omit `HH:MM` session timestamps). If the client session transcript (`transcript.jsonl` or exact usage summary) is accessible, tally actual cloud `turns`, `uncached_in`, `cache_read`, and `output`. When the window mixes heavy non-delegation work (planning, reviews, manual fixes, releases) and delegation/handoff turns cannot be isolated, report the window total as background and state `無法可靠拆分` for net savings (do not compute a misleading negative net value from unsplit totals); otherwise state `未提供後台計費統計`.
5. **Write `<project>/handdown-report/YYYY-MM-DD-<version>-<seq>.md`**:
   - Determine `<seq>` (`1`, `2`, ...) from existing `YYYY-MM-DD-<version>-*.md` files in `handdown-report/` and `llm-bridge-report/` (`<version>` e.g. `v0.1.1`).
   - Follow [references/card-template.md](./references/card-template.md) strictly:
     - H1: `# <version> -<seq>（<專案簡稱>）` so reports collected from different projects stay unambiguous when aggregated.
     - Classify each task with 1 of the 6 fixed `任務類型` tags; summarize retried/continued tasks on one summed row with tool limits (`X / Y（上限）`), `<原生狀態> / <交付分類>` (plus factual qualifiers/failure cause), and `+A / -B（保留 +C）`.
     - Include the `交付與保留產出摘要` table, the `接手明細` table (保留率, 雲端改動行, 續做次數 per task) and factual execution summary (efficiency, cloud handoff extent, failure causes, tool-budget sufficiency).
     - Keep full project name and file details (omit IP/port, local disk/binary paths, git commit hashes, and internal MR/PR URLs); anonymization happens later in `handdown` repo.
     - Compute `有效保留新增行數 × 15 output tokens` cleanly per [references/card-template.md](./references/card-template.md).
     - Separate Section 3 (facts only) from Section 4 (suggestions for `handdown`, prompting, or which work types remain suitable to delegate).
     - Append `<!-- recorded-task-ids: <id1>, <id2>, ... -->` at the very end.
6. **Verify**: Run `git status --short` in `<project>` and confirm `handdown-report/` does NOT appear.

## Red Flags (Do Not Do)

- Writing to `<project>/handdown-report/` before setting up `.gitignore` (`*`) and `<gitdir>/info/exclude`.
- Re-exporting tasks already listed in `<!-- recorded-task-ids: ... -->` of previous report files.
- Treating `verify_failed`, `gave_up`, or `needs_input` as zero retained output without checking surviving code, or attributing failures to the local model without evidence.
- Reporting unknown retained lines or unsplit cloud net savings as `0`, or subtracting an unsplit mixed-work session's total cloud `output` to claim negative net savings.
- Double-counting continuation runs of the same task or overlapping retained lines across sequential tasks touching the same file.
- Writing 保留率, 雲端改動行 or 接手比 as `0` when the attribution failed, averaging per-task 保留率 instead of weighting by lines, or counting cloud-written files no task touched as 雲端改動行.
- Putting prescriptive recommendations (such as which tasks to delegate next) into Sections 1–3 instead of Section 4.
- Inventing cloud token numbers, cache hit %, cloud model name, or remote inference host specs not directly observed.
- Recording IP addresses, ports, `base_url`, local binary/disk paths, git commit hashes, internal MR URLs, OS Build/driver numbers, or `HH:MM` timestamps in reports.
- Using box-drawing tables (`│ ─ ┼`) instead of standard GFM Markdown tables.
- Requiring external tools or services such as Heptabase MCP in the client project (this skill is 100% local-file only).
- Pasting `handdown stats` output or `stats.jsonl` lines into a card: they cover every project on the computer, do not match one batch, and carry project paths.
