# StudyDaddy

Template repo for turning any pile of course materials into structured study
artifacts — per-topic summaries, a layout-filled cheat sheet, and practice
sets (mock exam + per-topic drills) — using Claude.

StudyDaddy is generic: it makes no assumptions about filenames, file types,
or course structure. Drop your materials, tweak the config, run the build.

## Quick start

```bash
# 1. Clone
git clone <this-repo> my-course
cd my-course

# 2. Configure credentials
cp .env.example .env
# edit .env and set ANTHROPIC_API_KEY

# 3. Drop course materials (PDFs, slides, notes, example exams, anything)
cp -R /path/to/your/materials/* coursematerial/

# 4. Tweak config.yaml
#    - course_name, language
#    - cheatsheet.pages (page budget), columns, include[]
#    - practice.mock_exam, drills_per_topic

# 5. Build
#    From inside Claude Code: /sd-build
#    Outputs land in out/
```

## Layout

| Path             | Purpose                                                  |
|------------------|----------------------------------------------------------|
| `coursematerial/`| User drop-zone. Gitignored (contents never committed).   |
| `out/`           | Generated artifacts (summaries, cheatsheet, practice).   |
| `config.yaml`    | Course + artifact configuration.                         |
| `.claude/skills/`| Claude Code slash commands (`/sd-ingest`, `/sd-build`…). |
| `.claude/agents/`| Specialist subagents (classifier, summarizer, …).        |
| `bin/`           | Deterministic helpers (pdf extraction, catalog, render). |
| `templates/`     | LaTeX / layout templates for rendered artifacts.         |
| `prompts/`       | Shared prompt fragments used across skills and agents.   |

## Outputs

Everything generated lands under `out/`:

- `out/summaries/` — per-topic markdown summaries
- `out/cheatsheet.pdf` — landscape A4, columns-filled to the page budget
- `out/practice/` — mock exam + per-topic drills (style-anchored on any
  example exam found in `coursematerial/`)

## Requirements

- Claude Code (for `/sd-*` skills and subagents)
- `pdftotext` (from poppler) for PDF extraction
- `pandoc` + a LaTeX engine (e.g. `tectonic` or `xelatex`) for cheat-sheet
  rendering
- `ANTHROPIC_API_KEY` in `.env`
