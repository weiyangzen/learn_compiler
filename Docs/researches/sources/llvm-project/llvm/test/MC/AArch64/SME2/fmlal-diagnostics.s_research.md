# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmlal-diagnostics.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmlal-diagnostics.s`
Purpose: negative diagnostics for SME2 `fmlal` long multiply-accumulate forms.

Important symbols/configuration: cases validate vector-list cardinality, restricted indexed source register range `z0.h..z15.h`, ZA select register range `w8`-`w11`, vector select offset format `<immf>:<imml>` with even low bound and `imml = immf + 1`, required matrix suffix `.s`, and lane range `[0,7]`.

Dependencies: `llvm-mc`, `FileCheck`, SME2.

Integration role: protects the more specialized ZA slice syntax used by widening accumulate instructions, especially the two-lane range selector.

Risks/study notes: this file exposes a distinct selection syntax from `fmla/fmls`: `wX, a:b` instead of `wX, imm`. That syntax likely maps to tile row-pair selection and is a high-risk parser area because the constraints are relational, not just range-based.
