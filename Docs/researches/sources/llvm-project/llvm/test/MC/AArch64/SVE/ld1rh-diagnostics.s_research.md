# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rh-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rh-diagnostics.s`
Purpose: negative coverage for `ld1rh` replicated halfword loads. Important checks: offset multiples of 2 in `[0,126]`, destination widths `.h/.s/.d` only, restricted predicates, and MOVPRFX incompatibility. Integration role: validator for replicated 16-bit scalar loads with widening destinations. Risks/study notes: compare with `ld1rb-diagnostics.s` and `ld1rd-diagnostics.s` to see how size drives offset rules and allowed result widths.
