# Research: sources/llvm-project/llvm/test/MC/ARM/arm-thumb-cpus-default.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-thumb-cpus-default.s`
Purpose: tests default execution-state selection from triples/CPU choices by assembling `movs r0, r0` under ARM-only, ARM+Thumb, and Thumb-only targets. Important config: different triples and `CHECK-ARM-ONLY`/`CHECK-ARM-THUMB`/`CHECK-THUMB-ONLY` prefixes; integration role: ensures backend target selection feeds the right default assembler mode; study note: the same mnemonic intentionally yields A32 or T16 encodings depending on target.
