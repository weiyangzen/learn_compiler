# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshrnb-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqrshrnb-diagnostics.s`
Purpose: diagnostics for narrowing unsigned saturating rounded shift-right bottom `uqrshrnb`. It checks per-width immediate ranges, rejects non-widening source/destination width pairs, and disallows following `movprfx`.
