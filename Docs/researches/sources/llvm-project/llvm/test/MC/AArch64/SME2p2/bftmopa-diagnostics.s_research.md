# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bftmopa-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/bftmopa-diagnostics.s`
- Purpose: negative tests for `bftmopa`.
- Key coverage: validates destination ZA kind/range, 2-register list form, restricted ZK lane-register bank (`z20..z23` or `z28..z31`), lane immediate `[0,3]`, and element-width consistency.
- Dependencies: `+sme-tmop,+sme-b16b16`.
- Risks/study notes: this is a good study file for TMOP-style fourth-operand lane semantics and ZK restrictions.
