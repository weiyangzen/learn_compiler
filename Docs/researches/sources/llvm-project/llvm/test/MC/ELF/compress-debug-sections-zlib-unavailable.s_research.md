# Research: sources/llvm-project/llvm/test/MC/ELF/compress-debug-sections-zlib-unavailable.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/compress-debug-sections-zlib-unavailable.s`
Negative option test: requesting `-compress-debug-sections=zlib` without zlib support must fail with a specific message. This is build-configuration coverage, not assembler semantics per se.
