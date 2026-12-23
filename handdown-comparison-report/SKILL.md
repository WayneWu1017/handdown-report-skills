---
name: handdown-comparison-report
description: Use when writing or translating bilingual controlled handdown comparisons, including "整理 A/B 測試結果", "委派對照實驗", "純雲端比較", "寫模型比較報告", or updating docs/reports/ab-experiment/ or docs/reports/model-comparison/ and the corresponding benchmarks.
---

# handdown Comparison Reports

## Bilingual publication for both study types

> **Scope note**: Maintaining full bilingual pairs (`docs/reports/<study>/` + `docs/reports/en/<study>/`) is mandatory when publishing into `handdown`'s official `docs/reports/` and running `test_report_translations.py`. Personal or team repositories may publish single-language reports (`EN` or `ZH-TW`) and skip the `handdown`-specific exporter/site checks when those scripts are absent.

Apply this section to both branches below, including corrections. Translation-only work uses the published anonymized reports. No rerun or raw session access is needed to translate them.

- Keep the Traditional Chinese originals in `docs/reports/<study>/`, where `<study>` is `ab-experiment` or `model-comparison`. Mirror each report and its index at `docs/reports/en/<study>/` with exactly the same basename.
- After each H1 link the two pages. The original uses `[English](../en/<study>/<filename>.md) | **繁體中文**`. The English copy uses `**English** | [繁體中文](../../<study>/<filename>.md)`. Replace all placeholders, including for README files. Keep index and cross-study links in the reader's language and translate section anchors.
- Translate the whole public study, including the method, exclusions, uncertainty, failures, corrections, limitations and every raw row. Preserve task and arm IDs, model names, code, signed values, precision, units and table layout. Exclude private IDs and logs. Verify numbers against the original before publishing.
- Link English benchmark articles and English site pages to the English reports. Keep the exporter, JSON source paths and counts tied to originals only. Mirror changes to the top-level indexes and hardware profiles in both languages.
- Run `python -X utf8 -m unittest discover -s scripts -p test_report_translations.py` alongside the branch checks. Verify Markdown anchors and the technical meaning manually. Run `npm --prefix website run verify` when site navigation or data changes and the site is present.

## Choose the study by its control group

- **Delegation versus cloud only** (including paired reruns, reused baselines and private pilots). Follow [the cloud comparison workflow](./references/cloud-comparison.md) and stop there.
- **Scripted local model, engine, quantization or settings trials** without a cloud agent. Follow the local model workflow below.
- **Ordinary project work** without a control group. Use `handdown-field-report` for cards and publication. Keep both controlled study types out of field totals.

When a request says only “A/B”, inspect the run records and source directory to identify the control. Ask only if still ambiguous. For mixed inputs, publish separate reports.

## Local model references

| Item | Value |
| --- | --- |
| Reports Directory | `docs/reports/model-comparison/` |
| Index File | `docs/reports/model-comparison/README.md` |
| Top-level Index (only if the folder list changes) | `docs/reports/README.md` |
| Hardware Profiles (shared, link only) | `docs/reports/hardware-profiles.md` |
| Report Filename | `docs/reports/model-comparison/YYYY-MM-DD-<slug>.md` (append `-2` on collision) |
| Template and checks | [references/template.md](./references/template.md) |

## Local model workflow

1. **Gather raw data first, then write.** Per run you need: task id, model, status, wall time, turns, tool calls, verify attempts used (`N/3`), output tokens and reasoning tokens, prompt cache hit, and whether an independent re-run of the verify command agreed with the report. Take them from the saved handdown reports and the run log. Never type a number from memory.
2. **Compute every aggregate with a script** (pass counts, means, ratios, first-attempt passes). Do not do mental arithmetic for tables.
   - `verify attempts 1/3` means it passed (or ended) on the first verify. A task that passed on attempt 2 is NOT a "first attempt pass".
   - A ratio of means is `mean_a / mean_b`; say which is the numerator.
3. **Name the engine and the models exactly.** Give each model its code and name from `docs/reports/hardware-profiles.md` (e.g. `flash-next-iq3s`, `Qwen3.8-Flash-Next IQ3_S`, engine name `iq3_s`), and record the engine code in the header. A model missing from that file gets a new row there (never guess). Parameter counts and quantization come from the user or the engine's model list, never from guessing. If unsure, ask once. Mention when the models differ in both size and quantization, because then the result cannot be attributed to either alone. When the models ran on different engines, say that too: engine, kernel and quantization format all change together, so the result cannot be attributed to the model alone.
   - Also say how the model was switched: by hand in the engine, by changing handdown's `model`, or through `delegate_task`'s `model` parameter (only engines whose row says they switch per request).
4. **Anonymize private projects; public ones may be named.**
   - `handdown` itself is public: its commits, files and task descriptions may be written plainly.
   - Any other project is private unless the user says otherwise. Call it `專案 Y` (or `Z`), give only the tech stack and a generic task description (`新增一個 React 元件`). Do NOT write its name, paths, file or symbol names, commit hashes, UI strings, product domain, or the user's machine paths and email. After writing, grep the report for the project name and its distinctive words.
5. **Write the report** from [references/template.md](./references/template.md). Keep the methodology, the limitations section, and the "not comparable with field reports" notice.
6. **Update `docs/reports/model-comparison/README.md`**: add one row to the table. Do not edit `docs/reports/field/README.md`.
7. **Update the English results.** Link the English study in `docs/benchmarks/model-comparison.md`. Add comparable configurations to `docs/benchmarks/data/model-comparisons.json` by hand with repository-relative source paths, version, model code, counts and units. Check its machine and summary source before appending. Keep different hardware, task sets and one-off trials separate and label them in the article. Update `docs/benchmarks.md` and `docs/benchmarks/methodology.md` where coverage changed.
8. **Check the snapshot.** Mirror profile changes in `docs/benchmarks/hardware.md` and `docs/benchmarks/data/hardware.json`. Run `python scripts/export_benchmarks.py --check` and `python -m unittest discover -s scripts`. Manually compare curated metrics with their original tables.
9. **Check before finishing**. Verify source links, every figure and the intended diff. Do not commit or push unless asked.

## Local model red flags

- Adding comparison results to `docs/reports/field/`, its `At a Glance`, or any cumulative pass rate / token estimate. Putting two test methods in one table.
- Stating counts or averages that were not computed from the raw run records (a past report said "3/6 first-attempt passes" when it was 1/6).
- Treating `status: success` alone as a pass: re-run the verify command independently and check the tests were not edited.
- Writing a conclusion stronger than the sample (2–3 runs per cell is a direction, not a statistic). Say so in the limitations.
- Naming a private project, its files, commits, strings or domain; leaving a local path or email in the text.
- Guessing a model's name, size or quantization, or leaving the engine out of the header.
- Comparing numbers measured on different engines as if only the model had changed.
- Mixing in a different test method (for example the pure-algorithm question set) without a separate, clearly labelled section saying it is not comparable.
- Writing `docs/reports/README.md` or the folder READMEs as internal notes (rules, "do not…", instructions to maintainers). They are read by outside people on an open-source repo: describe what the reports are and how to read them, in neutral wording. Maintainer rules belong in the skills.
- Claiming cloud savings: a script-driven comparison has no cloud agent, so cloud cost is not measured.
