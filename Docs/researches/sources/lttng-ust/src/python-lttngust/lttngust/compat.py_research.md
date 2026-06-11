# Research: sources/lttng-ust/src/python-lttngust/lttngust/compat.py

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/python-lttngust/lttngust/compat.py`
Purpose: compatibility helper for deprecated `time.clock()`. Important symbol: `_clock()` chooses `time.perf_counter()` for Python > 3.2 else `time.clock()`; deps: `sys`, `time`. Integration role: shared time source for debug logging and registration timeout accounting across Python versions; risk/study note: very small shim, but it preserves Python 2 support assumptions throughout the package.
