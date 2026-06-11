# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvt-diagnostics.s

Source group: `group-006721-0c628cba9c2e`
Grouped report: `Docs/researches/groups/group-006721-0c628cba9c2e_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sqcvt-diagnostics.s`
- Purpose: negative diagnostic coverage for `sqcvt` vector-list syntax.
- Key configuration: `not llvm-mc ... -mattr=+sme2`; only assembler diagnostics are exercised.
- Coverage: invalid vector-list lengths/shapes, alignment/consecutiveness requirements for 4-vector lists, incompatible list element types, and invalid destination element width.
- Dependencies/integration: parser/validator coverage for list-form conversion syntax; no encoding or disassembly checks are present in this prompt subset.
- Risks/study notes: this file documents operand-shape rules more than opcode behavior. Since there is no matching positive file here, it only guards failure modes, not successful canonical encodings.
