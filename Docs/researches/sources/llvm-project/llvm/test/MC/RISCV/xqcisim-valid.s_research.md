# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcisim-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcisim-valid.s`
Positive encode/decode and alias test for `xqcisim`. It shows these hints reuse encodings that disassemble as ordinary instructions under `-M no-aliases` (for example `slti zero, zero, ...` or `c.slli zero, 0`) but print as Qualcomm hint mnemonics by default. Integration role is alias layer coverage over reserved/hint encodings. Risk: this is extremely dependent on alias precedence in both assembler and objdump. Study note: the `CHECK-NOALIAS` lines are the real implementation clue, exposing which base encodings each hint repurposes.
