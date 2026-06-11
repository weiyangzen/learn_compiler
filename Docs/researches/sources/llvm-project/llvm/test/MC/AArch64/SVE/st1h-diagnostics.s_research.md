# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1h-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1h-diagnostics.s`
Negative assembler test for `st1h` under `llvm-mc -triple=aarch64 -mattr=+sve`, using `FileCheck` to pin exact diagnostics and source echoing. It covers VL-scaled immediate bounds `[-8,7]`, restricted predicates `p0..p7` without suffixes, singleton vector-list syntax, scalar/scalar and scalar/vector addressing validation, vector-immediate index constraints (multiple of 2, `[0,62]`), and `movprfx` unpredictability checks; integration-wise this guards MC parser/semantic validation, with risk concentrated in brittle wording/line-number coupling.
