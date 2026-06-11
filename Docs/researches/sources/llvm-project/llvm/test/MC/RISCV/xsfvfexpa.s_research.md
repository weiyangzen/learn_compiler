# Research: sources/llvm-project/llvm/test/MC/RISCV/xsfvfexpa.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xsfvfexpa.s`
Single-op positive/negative test for `sf.vfexpa.v`. It validates encoding/disassembly under `+xsfvfexpa` and checks the precise missing-feature diagnostic otherwise. Integration role is smoke coverage for the SiFive vector exponential-approximation extension. Risk: extremely narrow coverage; operand constraints beyond one masked form are untested here. Study note: compare with `xsfvfexp.s` to see the difference between multi-feature gating and single-feature gating.
