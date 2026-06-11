# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st2d-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2d-diagnostics.s`
Negative regression for `st2d`, identical structure to `st2b-diagnostics.s` but with doubleword-specific `lsl #3` offset requirement. It covers multiples-of-2 VL offsets in `[-16,14]`, predicate/list validation, sequential-register enforcement, and `movprfx` hazards; study note: width changes only a few constraints, so this file is useful for spotting which diagnostics are element-size-derived.
