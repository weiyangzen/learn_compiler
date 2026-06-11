# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st2h-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2h-diagnostics.s`
Negative test for halfword pair stores `st2h`; key semantics are multiples-of-2 VL offsets in `[-16,14]`, required scalar offset shift `lsl #1`, predicate restriction to unsuffixed `p0..p7`, exact two-register list shape, sequential stride, and `movprfx` rejection. Risk is maintenance noise from repeated family patterns, but it gives width-localized failure messages.
