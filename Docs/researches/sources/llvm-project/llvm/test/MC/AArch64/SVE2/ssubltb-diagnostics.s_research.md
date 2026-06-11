# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubltb-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubltb-diagnostics.s`
Purpose: negative diagnostics for `ssubltb`. It verifies invalid element widths and disallows `movprfx` before the instruction, protecting assembler-side hazard analysis for this top/bottom mixed variant.
