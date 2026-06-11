# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1w-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldnt1w-diagnostics.s`
Purpose: negative coverage for `ldnt1w` parser/semantic validation. It checks VL-scaled immediate bounds, allowed result width (`.s` only), restricted predicate range `p0..p7`, single-register vector-list syntax, and movprfx hazard diagnostics. Risk/study note: this file documents several user-facing error contracts verbatim, so changes in parser wording or movprfx hazard analysis will break it.
