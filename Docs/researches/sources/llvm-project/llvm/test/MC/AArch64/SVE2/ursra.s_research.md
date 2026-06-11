# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ursra.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ursra.s`
Purpose: positive MC coverage for `ursra` over all widths at boundary immediates, plus an allowed unpredicated `movprfx` sequence. Study note: compare with `usra.s` and `ssra.s` for unsigned vs signed vs rounded accumulate opcode families.
