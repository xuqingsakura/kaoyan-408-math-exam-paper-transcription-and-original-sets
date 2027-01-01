# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### Added

- Real final-output screenshots for 408 and math exam papers in `assets/examples/`, plus `references/proposition-examples.md` with structural captions (408 full mock, 408 single-subject, math mock, math chapter review Q/A).
- Real final-output quality evidence screenshots in `assets/quality-evidence/`, plus `references/quality-evidence-examples.md` with check-by-check captions, measured counts, and a quality-record writing template.

## [1.0.0] - 2027-01-01

### Added

- Initial public release of the syllabus-driven **Kaoyan 408 & Math Exam Paper Transcription and Original Sets** skill.
- `SKILL.md` entry with triggers, core principles, original-proposition workflow, formula/keyword QA requirements, delivery gates, and maintenance/pluginization conventions.
- `references/mock-exam-blueprint.md`: 408 full-subject mock papers (10 sets) and four subject-specific sets (10 each).
- `references/kaoyan-math-proposition-playbook.md`: math 1/math 2 mock papers and chapter review sets, past-exam structure research, chapter scope boundaries, question-slot quotas, independent review, and edition/year handling.
- `references/formula-display-qa.md`: Word OMML and XeLaTeX formula display QA, including literal `\n`, missing glyphs, long-equation overflow, and formula-count invariants.
- `references/quality-gate.md`, `references/qa-checklist.md`, `references/metadata-sanitization.md`: quality gates, transcription/formatting checklists, and DOCX/PDF metadata sanitization.
- MIT license and project README.

### Notes

- Question design follows the applicable exam syllabus; target year and syllabus are confirmed at task time and are not hard-coded into templates.
- Future releases may add reusable scripts and a DeepSeek Harness plugin package. No plugin package is included in v1.0.0.
