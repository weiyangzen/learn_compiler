# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmopa-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmopa-diagnostics.s`
Negative parser tests for `fmopa za?.h, p?/m, p?/m, z?.h, z?.h`. It enforces predicate restrictions to unsuffixed `p0..p7`, a valid matrix destination (`za0.h`/`za1.h` in visible cases), and matching `.h` element widths on source vectors. Integration role is operand-class validation for predicate-controlled outer-product accumulate instructions.
