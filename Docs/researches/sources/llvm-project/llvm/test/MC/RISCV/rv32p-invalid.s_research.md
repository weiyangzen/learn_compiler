# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32p-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32p-invalid.s`
Negative `experimental-p` test with immediate overflows, RV64-only packed ops rejected on RV32, and even-register requirements for some pair-immediate forms. It is an important guardrail for an unstable extension surface; study note: many diagnostics here are pure extension gating rather than operand-class failures.
