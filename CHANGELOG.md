# Changelog

One entry per version. Dates are `YYYY-MM-DD`. This file starts with the handbook
release; earlier releases are recorded in the Changelog section of the docs site
(`docs/index.html`).

## Unreleased — 2026-11-30

### Added

- `AGENTS.md`: the engineering handbook. Hard rules, mental model, verified
  repository map, flood-engine and scanner internals, config schema and presets,
  theme layer, event log, installers, testing, traps, playbooks, review checklist,
  open questions, and the commands that recheck every number in it.
- `CHANGELOG.md`: this file.
- `README.md`: one line next to the documentation link launching contributors
  into `AGENTS.md`.

### Unchanged

- No Python file, installer, test, dependency or documentation page was modified.
  The application version stays 3.7.1 "Code Red".

### Recorded from the tree (not changed by this release)

- The command palette holds 18 commands. README.md and `docs/index.html` say 17.
- `tests/` holds 28 tests in 6 test modules (plus `conftest.py`). One to two of
  them fail on this tree; §9 and §13 of `AGENTS.md` name them and give the cause.
- README.md's preset table lists `scanner_threads` as a scanner thread count and
  says presets are selectable in the scanner setup. `config.apply_preset()`
  ignores `scanner_threads`, and the scanner setup reads `BUILTIN_PRESETS` only.
  The handbook records the code's behaviour; no code or README text was changed.
