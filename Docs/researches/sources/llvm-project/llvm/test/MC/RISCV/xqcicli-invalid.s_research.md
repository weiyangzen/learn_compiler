# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcicli-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcicli-invalid.s`
Negative tests for `Xqcicli` conditional-load-immediate instructions, both register-register-compare and register-immediate-compare families. It validates `x0` exclusions, exact operand counts, signed vs unsigned small-immediate domains (`[-16,15]` versus `[0,31]`), and feature gating when `-xqcicli`. Integration role is custom operand matcher diagnostics coverage. Risk: many instructions differ only by mnemonic suffix, so a bad TableGen predicate could slip through without this breadth; study note: the instruction naming convention encodes compare mode (`eq/ge/lt/ne`) and whether the compare/load operand is immediate (`...i`).
