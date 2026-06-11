# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st4w-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4w-diagnostics.s`
Negative diagnostics for `st4w`, mirroring other `st4*` files with multiples-of-4 VL offsets `[-32,28]`, `lsl #2` scalar offsets, predicate restrictions, exact four-register list requirements, stride checks, and `movprfx` rejection. Integration-wise it closes the width matrix for structured four-register store validation.
