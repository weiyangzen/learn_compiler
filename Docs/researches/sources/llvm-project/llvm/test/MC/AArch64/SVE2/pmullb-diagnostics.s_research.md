# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb-diagnostics.s`
Purpose: negative tests for generic `pmullb`, rejecting all invalid width pairings and forbidding execution after `movprfx`. Integration role is validator coverage for widening polynomial multiply bottom-half. Study note: `.q` is rejected as “invalid operand” rather than “invalid element width,” which hints at a distinct operand-class path in the matcher.
