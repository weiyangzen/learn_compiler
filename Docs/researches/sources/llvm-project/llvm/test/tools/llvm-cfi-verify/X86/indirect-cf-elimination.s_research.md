# Research: sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/indirect-cf-elimination.s

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/indirect-cf-elimination.s`
Protected-lineinfo derivative with an extra hand-written `fake_function` containing an indirect `callq *%rax` but no line-table info. The test ensures llvm-cfi-verify excludes unattributed indirect CF instructions from summary statistics.
