# Research: sources/llvm-project/llvm/test/MC/AArch64/expr-shr.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/expr-shr.s`
Purpose: checks consistent right-shift semantics on constant expressions across ELF and Darwin assembly printers. The key expression is `(~0 >> 62)` in `.quad`; integration is target printer spelling (`.xword` vs `.quad`) while numeric evaluation must remain `3`.
