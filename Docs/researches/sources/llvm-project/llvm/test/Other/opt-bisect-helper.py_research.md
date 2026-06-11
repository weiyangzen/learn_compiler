# Research: sources/llvm-project/llvm/test/Other/opt-bisect-helper.py

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/Other/opt-bisect-helper.py`
Purpose: binary-search helper for finding the highest `-opt-bisect-limit` that still satisfies a FileCheck pattern. Important symbols are CLI args `--start/--end/--optcmd/--filecheckcmd/--prefix/--test`, the templated `opt_command`, and the midpoint loop updating `start/end` from FileCheck’s return code. Risk: it closes `stderr` without reading it and assumes monotonic pass/fail behavior.
