# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-02.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/branch-range-02.py`
Builds many aligned small blocks to force branch-range issues due to alignment padding rather than instruction count inside a single block. Important configuration is `-align-all-blocks=8` and `blocks = 256 + 4`; study note is that the “range math” lives in comments and is part of the test oracle.
