# Research: sources/llvm-project/llvm/utils/lit/lit/TestTimes.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/TestTimes.py`
Persists per-test elapsed times in `.lit_test_times.txt` under exec root or source root fallback, and reloads them for smart ordering. `read_test_times()` tolerates malformed lines but can escalate through `lit_config.fatal`; `record_test_times()` writes negative times for failures so later heuristics can distinguish failed vs successful runs. Risk: format is ad hoc text and partial corruption affects scheduling.
