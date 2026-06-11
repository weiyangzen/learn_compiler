# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-ver.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-ver.s`
- Purpose/integration: version-gate regression for extended build attributes format recognition.
- Key/risk/study: the first byte is `0x37` instead of `0x41`, and the expected diagnostic is `unrecognized format-version`; this isolates top-level format validation from all later subsection parsing.
