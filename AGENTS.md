# Repository Guidelines

## Project Structure & Module Organization
The web client lives at `index.html` and pulls all behaviour and styling from `static/`. JavaScript (`static/script.js`) owns calendar logic, PDF hand-off, and UI state. Styles, fonts, and icons sit alongside it in `static/stylesheet.css`, `font.woff2`, and `favicon.ico`. The standalone automation script `generate_expense_report.py` creates PDFs from local JSON data and expects a `config.yaml` that declares personal details plus `paths.reports_dir` and `paths.output_dir`.

## Build, Test, and Development Commands
Use a lightweight server for local UI tweaks:
```bash
python3 -m http.server 8000
```
Run the PDF generator once `config.yaml` and monthly JSON files exist:
```bash
python3 generate_expense_report.py
```
Install its dependencies (`reportlab`, `pyyaml`) in your virtualenv before running.

## Coding Style & Naming Conventions
JavaScript uses two-space indentation, named functions, and camelCase identifiers; prefer `const`/`let`, strict equality, and early returns for validation (see selections handling in `static/script.js`). Keep CSS selectors descriptive and tied to template structure. Python code follows black-like 4-space indentation, docstrings, and noun-based function names—mirror the current style when extending the PDF generator.

## Testing Guidelines
No automated harness exists. For UI changes, reload the local server and validate calendar selection, email template generation, and PDF download in the browser console. For the Python path, create a dated sample JSON in the reports directory referenced by `config.yaml`, run the generator, and open the resulting PDF to confirm totals and formatting. Log validation errors instead of swallowing them silently.

## Commit & Pull Request Guidelines
Commits in history use short, imperative subjects (e.g., "Implement localStorage functionality..."). Keep bodies focused on rationale or side effects. Pull requests should link relevant issues, summarise UI changes, and include before/after screenshots for layout tweaks or PDF output samples. Mention any manual testing performed so reviewers can reproduce quickly.

## Configuration Notes
Store credentials or personal information only inside `config.yaml`, which stays local and untracked. If you need to share sanitized fixtures, place them under a dedicated `samples/` folder and strip sensitive data. Regenerate PDFs into the configured output directory to avoid committing binary artifacts.
