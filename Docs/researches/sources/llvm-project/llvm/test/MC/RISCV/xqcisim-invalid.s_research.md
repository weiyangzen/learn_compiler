# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcisim-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcisim-invalid.s`
Negative test suite for Qualcomm simulation-hint instructions. It covers immediate bounds for `qc.psyscalli` and `qc.pputci`, rejection of extraneous operands for pure hints (`qc.c.ptrace`, `qc.pcoredump`, `qc.ppregs`), required single-register operands for tracing/output/exit/syscall variants, and feature gating under `-xqcisim`. Integration role is parser diagnostics for hint instructions that are mostly encoded as special cases of otherwise ordinary opcodes. Risk: many diagnostics are generic “invalid operand,” so semantics are conveyed mainly by the valid file. Study note: the extension mixes immediate-only, zero-operand, and register-only hint forms.
