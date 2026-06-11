# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/Inputs/elf-packed-relocs1.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/Inputs/elf-packed-relocs1.s`
- Purpose/integration: packed relocation data fixture encoding an Android `APS2` relocation stream with multiple grouping modes.
- Key/risk/study: it demonstrates grouped-by-info, grouped-by-offset-delta, addend-present, and grouped-by-addend flags using SLEB128-encoded offsets/info/addends; useful as a canonical hand-written stream for packed-reloc decoder logic.
