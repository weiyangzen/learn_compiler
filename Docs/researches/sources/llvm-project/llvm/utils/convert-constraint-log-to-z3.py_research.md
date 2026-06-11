# Research: sources/llvm-project/llvm/utils/convert-constraint-log-to-z3.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/convert-constraint-log-to-z3.py`
Purpose: Converts `-debug-only=constraint-system` logs into a Python script using Z3’s Python API to re-check each constraint group. Important behavior: split on `---`, collect `x\d+` variables, emit `Int(...)`, `Solver()`, `s.add(...)`, and `assert(s.check() == ...)`; integration is purely text-to-text for debugging solver decisions. Risks: output variable order is nondeterministic because it iterates a `set`, and missing/malformed trailing satisfiability lines will generate weak diagnostics.
