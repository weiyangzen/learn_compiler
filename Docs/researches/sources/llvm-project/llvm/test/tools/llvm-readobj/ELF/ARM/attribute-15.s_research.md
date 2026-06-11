# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-15.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-15.s`
- Purpose/integration: compatibility-tag rendering with a longer vendor string payload.
- Key/risk/study: it confirms the string is preserved exactly and still classified as `AEABI Non-Conformant`; useful for string-handling rather than numeric mapping.
