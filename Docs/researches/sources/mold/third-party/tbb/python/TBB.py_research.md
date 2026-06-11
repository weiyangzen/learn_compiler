# Research: sources/mold/third-party/tbb/python/TBB.py

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/python/TBB.py`
- Purpose: compatibility wrapper module exposing the `tbb` package under `TBB` and supporting `python -m TBB`.
- Important symbols/configuration: re-exports `from tbb import *`, forwards `__all__` and `__doc__`, calls `tbb._main()` in script mode.
- Dependencies/integration role: keeps older entrypoint/import patterns working while the implementation lives in `tbb`.
- Risks/study notes: extremely thin; any CLI or API behavior comes from `tbb`, not this file.
