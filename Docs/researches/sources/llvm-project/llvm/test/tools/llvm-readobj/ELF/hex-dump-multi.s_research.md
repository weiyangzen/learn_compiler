# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/hex-dump-multi.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/hex-dump-multi.s`
- Purpose/integration: regression for multiple `-x` hex-dump requests over repeated section names, including ELF unique sections.
- Key/risk/study: there are two `.a` sections and one `.b`; the test ensures dump order follows requests/object order and that unique sections with the same printed name are not collapsed.
