# Research: sources/llvm-project/llvm/utils/bugpoint_gisel_reducer.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/bugpoint_gisel_reducer.py`
Purpose: Automates reduction of GlobalISel `llc` failures by extracting a specific `LLVM ERROR` signature and feeding bugpoint a custom compile-check command. Key functions are `run_llc`, `run_bugpoint`, and `run_bugpoint_check`; it depends on a build tree containing `llc`, `opt`, and `bugpoint`, plus a regex for matching failing opcodes/intrinsics. Risks/study: Python-version fragility (`stderr` bytes vs regex text, `NamedTemporaryFile` string writes), and several `raise` statements are bare outside exception handlers, which is not robust error handling.
