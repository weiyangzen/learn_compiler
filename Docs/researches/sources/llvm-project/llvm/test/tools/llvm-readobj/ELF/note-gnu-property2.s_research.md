# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-gnu-property2.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/note-gnu-property2.s`
- Purpose/integration: truncated-property regression where the note advertises a 4-byte property payload that is too small to hold a complete property entry.
- Key/risk/study: expected output is the high-level placeholder `<corrupted GNU_PROPERTY_TYPE_0>` rather than a more specific property decode; this tests top-level note corruption detection.
