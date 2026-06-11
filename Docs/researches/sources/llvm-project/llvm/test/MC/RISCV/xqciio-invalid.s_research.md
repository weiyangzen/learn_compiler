# Research: sources/llvm-project/llvm/test/MC/RISCV/xqciio-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqciio-invalid.s`
Negative tests for Qualcomm external I/O load/store words. It validates address syntax must be `imm(reg)`, immediate alignment/range `[0,16380]` in 4-byte steps, destination nonzero-register requirement for `qc.inw`, and feature gating under `-xqciio`. Integration role is operand parser diagnostics for memory-style custom I/O ops. Risk: these checks assume the extension does not permit bare-register zero-offset syntax except through the alias file’s explicit `(xN)` form. Study note: the error split between “expected register” and immediate-range diagnostics shows the parser stages.
