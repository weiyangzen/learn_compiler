# Research: sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/mcdc-const.cpp

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/mcdc-const.cpp`
Small MC/DC decision source where the condition `(a && 1) || (0 && d) || 0` contains folded constants but still produces observable decision behavior over several test calls. It is useful for verifying that irrelevant constant conditions do not inflate MC/DC requirements.
