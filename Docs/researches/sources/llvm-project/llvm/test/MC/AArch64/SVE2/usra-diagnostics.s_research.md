# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/usra-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usra-diagnostics.s`
Purpose: diagnostics for unsigned shift-right-and-accumulate `usra`. It checks immediate bounds, rejects mismatched source widths, and disallows predicated `movprfx` before the instruction.
