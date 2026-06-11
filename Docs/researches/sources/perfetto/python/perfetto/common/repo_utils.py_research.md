# Research: sources/perfetto/python/perfetto/common/repo_utils.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/common/repo_utils.py`
- Utility for locating the repository root by walking upward until `perfetto.rc` is found.
- Important symbols: `repo_root()` returns absolute root or `None`; `repo_dir(rel_path)` joins a relative path against that root, or against `''` if not found.
- Dependency is only `os`; comment notes compatibility with “amalgamated” scripts where `__file__` may live under different top-level layouts.
- Risks/study notes: if `perfetto.rc` is absent, `repo_dir` returns a relative path rather than failing, which can hide lookup errors.
