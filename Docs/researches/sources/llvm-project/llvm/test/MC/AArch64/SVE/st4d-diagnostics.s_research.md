# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st4d-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4d-diagnostics.s`
Negative regression for `st4d`, with multiples-of-4 VL offsets `[-32,28]`, required `lsl #3`, predicate restrictions, vector-count validation, sequential stride, and `movprfx` rejection. Study note: this file combines both width-derived offset semantics and four-register list-shape rules, making it a compact summary of structured-store diagnostics.
