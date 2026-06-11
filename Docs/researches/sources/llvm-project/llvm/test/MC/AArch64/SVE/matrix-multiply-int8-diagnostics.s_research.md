# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-int8-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/matrix-multiply-int8-diagnostics.s`
Purpose: negative tests for `ummla/smmla/usmmla`, `usdot`, and `sudot` under `+i8mm`. It validates element widths, restricted indexed vector register class `z0.b..z7.b`, lane ranges `[0,3]`, and the special rule that predicated `movprfx` cannot prefix these instructions. Risk: multiple custom diagnostics here are tied to matrix-multiply extension semantics rather than generic SVE rules.
