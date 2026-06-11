# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-A.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-A.s`
- Purpose/integration: CPU profile decoding for ASCII-valued ARM EABI profile tags.
- Key/risk/study: `'A'` is emitted as numeric `65` and must be described as `Application`; this confirms that character literals survive assembly and are interpreted symbolically by the dumper.
