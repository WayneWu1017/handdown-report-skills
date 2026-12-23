# handdown report skills

Community-ready workflow skills and Markdown templates for collecting, anonymizing, and consolidating [handdown](https://github.com/WayneWu1017/handdown) local-LLM evaluation reports. Works out of the box using plain local Markdown files—no external PKM tool required.

## Workflow Overview

```text
<project>/.handdown/tasks/
   │
   ▼  (1) handdown-collect-report
<project>/handdown-report/YYYY-MM-DD-<version>-<seq>.md   (git-ignored raw evaluation note)
   │
   ▼  (2) handdown-field-report  (default source: local Markdown; optional: Heptabase adapter)
docs/reports/field/YYYY-MM-DD-<version>-<stack-slug>.md + README.md  (anonymized & cumulative metrics)

Controlled experiments (paired A/B or scripted local model/engine benchmarks):
   └─▶ (3) handdown-comparison-report
       docs/reports/{ab-experiment,model-comparison}/
```

| Skill | Use |
| --- | --- |
| [`handdown-collect-report`](./handdown-collect-report/SKILL.md) | Client-side collector: reads local `.handdown/tasks/` runs, computes retained `+lines` and takeover metrics, and writes a git-ignored report inside `<project>/handdown-report/`. |
| [`handdown-field-report`](./handdown-field-report/SKILL.md) | Consolidates local evaluation notes (or optional Heptabase cards) into anonymized field reports, recomputes cumulative pass rates and gross transfer totals, and syncs bilingual/benchmark docs when publishing to `handdown`. |
| [`handdown-comparison-report`](./handdown-comparison-report/SKILL.md) | Guides controlled cloud-only vs. delegation A/B experiments (`ab-experiment/`) and scripted local model/engine trials (`model-comparison/`). |

## Source Adapters & Personal Setup

- **Default (Zero dependencies)**: `handdown-field-report` reads `<project>/handdown-report/*.md` directly via [`references/sources/local-markdown.md`](./handdown-field-report/references/sources/local-markdown.md) and tracks processed batches using `<!-- recorded-task-ids: ... -->`.
- **Optional Heptabase adapter**: Teams using Heptabase MCP can enable [`references/sources/heptabase.md`](./handdown-field-report/references/sources/heptabase.md). Keep your own whiteboard names/IDs, archive board, and hardware table rules inside **Heptabase Space Instructions** (`read_space_instructions`) so nothing environment-specific lives in these skills.
- **Single-language vs. Official `handdown` PRs**: Personal or internal team repositories can publish in a single language (`EN` or `ZH-TW`). Submitting reports to `handdown`'s official `docs/reports/` requires both Traditional Chinese originals and matching `docs/reports/en/` mirrors plus passing `test_report_translations.py`.

## Installation

Clone this repository next to your project (or once into a shared tools folder) and link the skills you want into your agent's skills directory (for example `.agents/skills/`, `.claude/skills/`, or `~/.codex/skills/`). Keeping generated reports, task logs, and credentials outside this repository avoids committing private data.

### Windows (NTFS Junctions)

Run in PowerShell inside this checkout to link all three skills into a sibling `handdown` repo (skips paths that already exist; back up existing folders first if upgrading from copies):

```powershell
$skills = Join-Path (Resolve-Path ..) 'handdown\.agents\skills'
New-Item -ItemType Directory -Force -Path $skills | Out-Null
foreach ($name in 'handdown-collect-report','handdown-field-report','handdown-comparison-report') {
    $link = Join-Path $skills $name
    if (-not (Test-Path -LiteralPath $link)) {
        New-Item -ItemType Junction -Path $link -Target (Resolve-Path $name).Path
    }
}
```

### macOS / Linux (Symlinks)

```bash
skills_dir="../handdown/.agents/skills"
mkdir -p "$skills_dir"
for name in handdown-collect-report handdown-field-report handdown-comparison-report; do
    [ -e "$skills_dir/$name" ] || ln -s "$(pwd)/$name" "$skills_dir/$name"
done
```

Keep those local links ignored via `.git/info/exclude` if the target repo does not track them. To expose only the client collector across all projects, link just `handdown-collect-report` into your global agent skills folder (e.g., `~/.codex/skills/handdown-collect-report`).

## Contributing / Syncing Edits

Run `git pull --ff-only` before editing. Edits made through a junction or symlink modify this checkout directly—review `git diff`, check that no private project paths, card UUIDs, or credentials slipped in, then commit and push here.
