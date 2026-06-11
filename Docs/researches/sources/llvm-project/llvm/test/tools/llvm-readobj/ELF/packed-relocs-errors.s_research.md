# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/packed-relocs-errors.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/packed-relocs-errors.s`
- Purpose/integration: split-file negative suite for Android packed relocation diagnostics in both readobj and readelf.
- Key/risk/study: the variants cover invalid magic (`APS9`), malformed/truncated SLEB128 reads, premature stream end at multiple stages, and oversized relocation groups; the exact warning text and section index are part of the interface under test.
