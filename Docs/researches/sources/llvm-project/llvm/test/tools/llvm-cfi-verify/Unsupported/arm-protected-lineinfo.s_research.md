# Research: sources/llvm-project/llvm/test/tools/llvm-cfi-verify/Unsupported/arm-protected-lineinfo.s

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/Unsupported/arm-protected-lineinfo.s`
ARMv7 version of the protected-jump-table pattern, but the test expects llvm-cfi-verify to reject the architecture as unsupported. The assembly still mirrors real ARM CFI idioms, so it doubles as a boundary-case fixture for disassembler initialization failure.
