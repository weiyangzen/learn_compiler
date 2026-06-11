# Research: sources/llvm-project/llvm/utils/lit/lit/formats/shtest.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/formats/shtest.py`
Thin wrapper format for shell-script tests. It stores `execute_external`, extra substitutions, and preamble commands, then delegates execution to `lit.TestRunner.executeShTest()`. Integration role: primary LLVM regression-test format.
