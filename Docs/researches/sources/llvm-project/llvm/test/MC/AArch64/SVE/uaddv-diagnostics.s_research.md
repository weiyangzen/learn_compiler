# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uaddv-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uaddv-diagnostics.s`
Negative reduction test for `uaddv`, checking destination/source width pairing, scalar destination register class, restricted predicates, and `movprfx` hazards. Study note: the visible destination is a scalar SIMD register (`b/h/s/d` or `d` depending on width), not an SVE `z` register, which is why wrong scalar classes are caught here.
