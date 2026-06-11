# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-136.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-136.s`
- Purpose/integration: compatibility-tag decode check for a nonconformant vendor string.
- Key/risk/study: `Tag_compatibility, 136, "Foo Corp"` must print `AEABI Non-Conformant`; this validates mixed numeric-plus-string attribute rendering.
