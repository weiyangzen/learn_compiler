# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fminnm.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fminnm.s`
Purpose: positive encode/decode coverage for SME2 `fminnm`.

Important symbols/configuration: standard SME2 test harness; covers `.d`, `.h`, `.s`, scalar/list third operands, and 4-register list forms. Printed syntax is canonicalized the same way as sibling files.

Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`, `sed`, SME2.

Integration role: verifies opcode separation for the non-NaN-propagating minimum instruction while preserving shared operand grammar.

Risks/study notes: paired comparison with `fmin.s` is useful for locating the opcode bit differences attributable to `nm` semantics.
