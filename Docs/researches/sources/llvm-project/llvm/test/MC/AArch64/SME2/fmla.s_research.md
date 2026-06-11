# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmla.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmla.s`
Purpose: exhaustive positive coverage for SME2 `fmla` encodings.

Important symbols/configuration: `RUN` lines include `+sme2,+sme-f64f64`; the file spans:
- `.d` and `.s` ZA destinations
- `vgx2` and `vgx4`
- scalar vector sources, lane-indexed sources, and vector-list sources
- shorthand syntax canonicalized into explicit `vgx*`
- wraparound list printing near `z31`

Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`, `sed`, SME2, `sme-f64f64`.

Integration role: central opcode/printing regression suite for SME2 tile FMA instructions.

Risks/study notes: this is one of the densest files in the set. Studying it by operand-class blocks is more tractable than linearly. The repeated paired lines with and without explicit `vgx*` confirm parser aliases, while the encoding comments let you correlate which bitfields encode element size, list size, lane indexing, and source kind.
