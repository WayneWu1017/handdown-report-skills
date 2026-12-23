# Source Adapter: Local Markdown (Default)

Use this adapter whenever no external PKM source is configured, or when consolidating raw evaluation reports directly from local `<project>/handdown-report/*.md` (and legacy `<project>/llm-bridge-report/*.md`) files produced by `handdown-collect-report`.

## 1. Locate Unrecorded Batches

1. Ask for or locate the source project directory (or multiple project directories) containing `handdown-report/` or `llm-bridge-report/`. Ignore `README.md` inside those directories.
2. Scan existing published field reports (e.g., `docs/reports/field/*.md`, excluding `README.md`) for:
   - `<!-- recorded-task-ids: ... -->`
   - `<!-- heptabase-card-id: <uuid> -->` (when historical reports in the repo came from Heptabase)
3. Inspect each raw report in `<project>/handdown-report/*.md` and `<project>/llm-bridge-report/*.md`:
   - Read its `<!-- recorded-task-ids: ... -->` comment at the bottom.
   - Any raw report whose task IDs are NOT yet covered by existing published reports is unrecorded.
   - **Legacy / deduplication check**: A raw report re-exported from old task records may duplicate a published report written before `recorded-task-ids` existed. Before writing a new file, compare test date, task count, wall time, and `+lines` against existing reports; skip duplicates instead of double-counting.

## 2. Resolve Hardware, Engine, and Model

- Read `推論機`, `引擎`, and `模型` from the raw report header.
- **If publishing in a repo with `docs/reports/hardware-profiles.md`**:
  - Reuse matching existing codes (do **not** invent a new machine code for OS Build updates such as `26200` → `26300`).
  - Add any newly seen machine, engine, or model to `docs/reports/hardware-profiles.md` (and mirror into English profiles + `docs/benchmarks/hardware.md` / `docs/benchmarks/data/hardware.json` when publishing to `handdown`). Never put IP/port, local paths, or engine/model details into the machine row.
- **If writing for a standalone/personal repo without `hardware-profiles.md`**:
  - Keep consistent descriptive slugs (`<os>-<gpu>`, `<engine>`, `<model>`) across batches and document hardware/quantization/`n_ctx` in the report header or a simple profiles index.

## 3. Provenance Marker (Without Leaking Private Names)

- Copy the anonymized batch's `<!-- recorded-task-ids: <id1>, <id2>, ... -->` into the original public report under `docs/reports/field/` so future incremental runs skip already-published batches.
- Keep `<!-- recorded-task-ids: ... -->` **out** of English translations and public JSON exports.
- Never write local project directory names or raw file paths inside HTML comments of anonymized public reports.
