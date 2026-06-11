# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/feature-sme2-implies-sme.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/feature-sme2-implies-sme.s`
Purpose: feature implication test proving `+sme2` is sufficient for an SME instruction.

Important symbols/configuration: `addha za0.s, p0/m, p0/m, z0.s` is assembled with `-mattr=+sme2`; `FileCheck` asserts absence of `instruction requires: sme`.

Dependencies: `llvm-mc`, `FileCheck`, AArch64 feature dependency modeling.

Integration role: validates target-feature inheritance rather than instruction encoding itself.

Risks/study notes: this is a small but important policy guard; if feature implication tables regress, many higher-level SME2 tests could fail indirectly or produce misleading diagnostics.
