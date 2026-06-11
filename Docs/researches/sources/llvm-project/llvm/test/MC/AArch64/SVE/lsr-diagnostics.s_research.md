# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lsr-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsr-diagnostics.s`
Purpose: diagnostic twin of `lsl-diagnostics.s` for logical right shift. It fixes immediate ranges to `[1,width]` instead of `[0,width-1]`, preserves the same destination/source tying, element-width, restricted-predicate, and movprfx rules. Risk: boundary semantics are easy to break because `#0` is invalid for `lsr` but valid for `lsl`.
