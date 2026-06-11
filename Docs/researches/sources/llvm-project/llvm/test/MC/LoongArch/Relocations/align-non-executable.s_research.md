# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/align-non-executable.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/align-non-executable.s`
Purpose: tests that label differences in a non-executable section containing instructions still get `ADD64/SUB64` relocations when relaxation can vary the gap across an alignment directive. Important symbols are `.L1`, `.L2`, `.dummy`, and the `la.pcrel` that introduces relaxability. Role: guards section-agnostic relocation logic for symbolic differences. Study note: executable vs non-executable is not the deciding factor here; variability of layout is.
