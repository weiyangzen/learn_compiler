# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-9.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-9.s`
- Purpose/integration: ARM EABI mapping coverage for value `9`.
- Key/risk/study: the file checks `ARM v6K` plus `512-byte` extended alignment wording; failures should localize to the same decoder used by the neighboring alignment tests.
