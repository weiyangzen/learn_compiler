# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sli-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sli-diagnostics.s`
Purpose: negative tests for `sli`, checking width-dependent immediate ranges, rejecting mismatched element sizes, and forbidding use after `movprfx`. Integration role is immediate/operand validation for shift-left insert. Study note: legal immediates are zero-based here (`[0,7]`, `[0,15]`, `[0,31]`, `[0,63]`), unlike the narrow-shift families that start at `1`.
