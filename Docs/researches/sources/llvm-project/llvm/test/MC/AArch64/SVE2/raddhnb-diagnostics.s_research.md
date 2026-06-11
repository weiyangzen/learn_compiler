# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnb-diagnostics.s`
Purpose: negative tests for `raddhnb`, rejecting same-width operands instead of widened/narrowed pairs and forbidding following `movprfx`. Integration role is validator coverage for rounding add-narrow-bottom instructions. Study note: all legal forms narrow from a wider source element size to a smaller destination size; the bad cases make that pattern explicit.
