# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1b-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1b-diagnostics.s`
Purpose: negative diagnostics for non-temporal byte stores `stnt1b`. It covers invalid result vector types, invalid base vector widths, invalid offset forms, restricted predicates `p0..p7`, malformed vector lists, and `movprfx` incompatibility; this is one of the denser semantic validation files.
