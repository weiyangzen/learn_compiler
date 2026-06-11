# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uminv-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uminv-diagnostics.s`
Negative reduction test for `uminv`, checking invalid width/destination combinations, wrong scalar register class, restricted predicates, and `movprfx` hazards. Like `umaxv-diagnostics.s`, it documents that reduction outputs are scalar SIMD registers whose size matches the reduced element width.
