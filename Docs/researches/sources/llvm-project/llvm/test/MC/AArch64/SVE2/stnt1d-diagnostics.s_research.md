# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1d-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1d-diagnostics.s`
Purpose: diagnostics for non-temporal doubleword store `stnt1d`. It validates result type restrictions, base vector width, invalid register offsets, restricted predicates, vector-list shape, and `movprfx` hazards, pinning a broad slice of parser semantics.
