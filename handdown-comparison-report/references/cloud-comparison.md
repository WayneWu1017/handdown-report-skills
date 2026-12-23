# Cloud delegation comparisons

Use this workflow when A requests delegation and B uses the cloud agent alone. Keep runs where A chose to do the work itself or took over after a local failure. Record actual delegation and independent verification separately.

## Reconstruct the test

1. Read the original run logs and the closest report in `docs/reports/ab-experiment/`. Record build, cloud client/model, local profile codes, start revision, test command, session isolation, order, repetitions and inclusion rules. Identify any shared B group, excluded or interrupted runs, missing measurements and changes to the tests.
2. Compute from run records with a script. Deduplicate message IDs across the session and subtasks. Record cache write duration, pricing weights and corrections. Use a separate raw column for unadjusted usage. Never infer measured cloud usage from retained lines.
3. Sum weighted usage by arm. Compute savings as `100 × (B − A) / B` for positive B, preserving negative results. Report wall time, task-level variation, test results and limitations. Check both arms cover the same tasks and attempts. For a reused baseline, verify compatibility with its source and count B only once in run inventories.
4. Publish anonymized Traditional Chinese findings in `docs/reports/ab-experiment/YYYY-MM-DD-<slug>.md` and link them from its README. Exclude private project names, paths, identifiers, prompts and logs. Keep incomplete observations explicit. Never invent rows to match totals.

5. Publish the matching full English report and index entry under `docs/reports/en/ab-experiment/` following the bilingual instructions in [SKILL.md](../SKILL.md). Keep A as the delegated arm and B as cloud-only. Explain whether B was reused. Preserve the distinction between a median across tasks and savings calculated from totals. Link both reports immediately below their titles.

## Appendix for the exporter

Use one row per observed run. Replace the sample placeholders. Use stable T or W numbers, A/B and positive attempt numbers. The numeric columns take integers. Use the comparable corrected value under 加權用量. Record any incomplete runs separately with reasons and reconcile exclusions in the report.

| 題 | 組 | 次 | 加權用量 | 驗證 | 委派 | 地端狀態 | 牆鐘（秒） |
| --- | --- | ---: | ---: | --- | ---: | --- | ---: |
| T1 | A | 1 | <tokens> | <驗證結果> | <次數> | <狀態> | <seconds> |
| T1 | B | 1 | <tokens> | <驗證結果> | — | — | <seconds> |

Include the same appendix in English, with one row per original run in the original order. Translate the column names and outcomes. Keep the original table in Chinese for the exporter. Omit the attempt column in both versions when the historical table has none.

| Task | Arm | Attempt | Price-weighted usage | Verification | Delegations | Local status | Wall time (s) |
| --- | --- | ---: | ---: | --- | ---: | --- | ---: |
| T1 | A | 1 | <tokens> | <result> | <count> | <status> | <seconds> |
| T1 | B | 1 | <tokens> | <result> | — | — | <seconds> |

## Publish and verify

- **In `handdown`**: `scripts/export_benchmarks.py` discovers reports automatically from `docs/reports/ab-experiment/YYYY-MM-DD-*.md` plus the matching summary rows in `docs/reports/ab-experiment/README.md` and `docs/reports/en/ab-experiment/README.md`. Two-arm studies export to `docs/benchmarks/data/ab-experiments.json`, and 3+ arm studies export to `docs/benchmarks/data/three-way-experiments.json`. Add an `AB_BASELINES` entry in `scripts/export_benchmarks.py` only when an A-only rerun reuses controls from an earlier experiment; extend the exporter and tests if the report uses a new table layout. (In standalone/personal repos without the exporter, omit this step.)
- Update `docs/benchmarks/cloud-savings.md` with a link to the English report, scope, costs and time. Review `docs/benchmarks.md`, methodology, relevant failure cases and both root READMEs for stale claims. Keep independent runs, shared controls and exploratory pilots separate.
- From the repo root run `python scripts/export_benchmarks.py`, `python scripts/export_benchmarks.py --check` and `python -m unittest discover -s scripts`. Compare run counts, totals, time and percentages in `docs/benchmarks/data/ab-experiments.json` (or `three-way-experiments.json`) and the article against the original. Document conflicting figures with evidence. Keep the field and local-model totals unchanged. Commit or push only on request.
