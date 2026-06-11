# Research: sources/llvm-project/llvm/test/MC/RISCV/zfa-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zfa-invalid.s`
General negative test for Zfa-specific operand semantics. It verifies `fcvtmod.w.d` only accepts `rtz`, rejects unsupported floating-point immediates for `fli.{s,d,h,q}`, forbids symbolic pseudo-values like `-inf`/`-nan`, rejects decimal spellings of minima where the assembler expects canonical named forms, and rejects integer literals for `fli.s`. Integration role is semantic-operand validation for the assembler’s floating-constant parser. Risk: these diagnostics depend on exact constant-normalization policy, which can evolve. Study note: this file is more about assembler constant recognition rules than instruction encoding.
