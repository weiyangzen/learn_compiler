# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lastb-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lastb-diagnostics.s`
Purpose: negative validation for `lastb`, paralleling `lasta`. Important checks: restricted predicates, destination/result width compatibility, and MOVPRFX incompatibility. Integration role: validates the “last before/last bottom” counterpart instruction under the same parser rules. Risks/study notes: almost identical to `lasta-diagnostics.s`; differences are mnemonic-only.
