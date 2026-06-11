# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/nmatch-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/nmatch-diagnostics.s`
Purpose: negative validator coverage for `nmatch`, mirroring `match-diagnostics.s`: restricted governing predicate range, `/z` requirement, valid destination predicate class, valid element widths, and MOVPRFX incompatibility. Integration role is ensuring the assembler distinguishes `nmatch`’s predicate result rules from generic predicate ops. Study note: the rule set is the same as `match`; only the opcode family changes.
