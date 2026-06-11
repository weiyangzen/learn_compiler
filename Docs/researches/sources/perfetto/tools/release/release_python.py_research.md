# Research: sources/perfetto/tools/release/release_python.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/release/release_python.py`
- Purpose: two-stage automation for releasing the Python package: bump version in `python/setup.py`, then publish from a landed commit and update `download_url`.
- Important symbols/config: `SETUP_PY_PATH`, platform-specific `VENV_PYTHON`, `check_git_clean()`, `bump_version()`, `publish(commit)`, regex extraction/rewrite of `version=` and `download_url=`.
- Dependencies/integration: requires repo-root execution, existing `.venv`, `build` and `twine`, clean git tree, and a manual PR/landing flow between stages.
- Risks/study notes: edits `setup.py` in-place while temporarily checked out to a commit; assumes formatting matches the regexes; build artifacts are cleaned, but failures after PyPI upload still require careful manual follow-through.
