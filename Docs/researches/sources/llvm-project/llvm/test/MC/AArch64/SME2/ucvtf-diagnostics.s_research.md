# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ucvtf-diagnostics.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ucvtf-diagnostics.s`
- Purpose: negative tests for `ucvtf` grouped conversion.
- Important symbols/config: `not llvm-mc` under `+sme2`; diagnostic text is checked exactly.
- Covered failures: bad vector-list counts, bad starting-register alignment for 2-register groups, mismatched source/destination list lengths, and wrong register suffix classes.
- Dependencies/integration: validates grouped-list parsing for conversion instructions rather than arithmetic.
- Risks: exact wording dependence; only `.s` forms are visible.
- Study notes: demonstrates that `ucvtf` accepts paired or 4-wide grouped lists and enforces matching element types/list shapes strictly.
