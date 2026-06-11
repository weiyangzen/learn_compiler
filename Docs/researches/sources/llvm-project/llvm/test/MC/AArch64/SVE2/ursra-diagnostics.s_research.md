# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ursra-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ursra-diagnostics.s`
Purpose: diagnostics for unsigned rounding shift-right-and-accumulate `ursra`. It validates per-width immediate ranges, rejects mismatched source widths, and specifically forbids predicated `movprfx` before the instruction.
