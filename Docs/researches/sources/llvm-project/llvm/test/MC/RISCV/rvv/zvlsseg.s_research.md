# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvlsseg.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvlsseg.s`
Purpose: Large positive coverage matrix for RVV segment load/store instructions, including unit-stride, fault-only-first, strided, unordered indexed, ordered indexed, and store counterparts.
Important symbols/configuration: Uses `+v` with `-M no-aliases`; enumerates NF=2..8, EEW 8/16/32/64, masked/unmasked forms, and both register and `0(base)` syntax normalization. Gating messages distinguish `V`/`Zve32x` from `V`/`Zve64x` for 64-bit EEW cases.
Dependencies/integration: Core MC/disassembler regression suite for a large opcode surface. Also checks syntax canonicalization by disassembling `0(a0)` back to `(a0)`.
Risks/study notes: This is primarily a coverage table, so maintenance risk is high when mnemonic formatting or alias policy changes. Study one NF block and one store/load subtype first, then generalize the encoding pattern.
