# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/packed-relocs-empty.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/packed-relocs-empty.s`
- Purpose/integration: minimal empty `SHT_ANDROID_REL`/`APS2` stream test.
- Key/risk/study: the relocation section contains only the `APS2` magic plus zero relocation count and zero initial offset; expected output is an empty relocation subsection, so this is the base-case decoder smoke test.
