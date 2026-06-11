# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/mls.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/mls.s`
Purpose: positive encoding/disassembly checks for `mls` on `.b/.h/.s/.d` and MOVPRFX compatibility. Dependencies are standard MC round-trip tools. Risk: destructive ternary instructions are sensitive to prefix-state handling, so this complements `mla.s` and `msb.s`.
