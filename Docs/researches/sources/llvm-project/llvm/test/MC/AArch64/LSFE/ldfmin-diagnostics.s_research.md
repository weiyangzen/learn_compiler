# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmin-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmin-diagnostics.s`
Negative operand tests for `ldfmin`/`ldbfmin` and all ordering suffixes. Like the rest of the LSFE diagnostics, it checks only legal FP width pairings and simple `[xN]`/`[sp]` addressing. Integration role is parser/validator coverage for the min family; study note: the diagnostic structure is intentionally uniform across LSFE operations.
