# Research: sources/llvm-project/llvm/test/MC/RISCV/xsfvfexp.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xsfvfexp.s`
Single-instruction test for SiFive vector floating-point exponential function `sf.vfexp.v`. It proves the instruction is accepted when any one of `+xsfvfexp32e`, `+xsfvfexp16e`, or `+xsfvfbfexp16e` (with `+zvfbfmin`) is present, and rejected otherwise with a combined feature-requirement diagnostic. Integration role is feature predicate coverage for a shared opcode across multiple extension variants. Risk: a single opcode under multiple feature flags is easy to mis-gate. Study note: this file is about feature logic more than operand space.
