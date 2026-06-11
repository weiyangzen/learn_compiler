# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-short.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-short.s`
- Purpose/integration: companion negative test where a subsection length is encoded too short, again targeting robust `.ARM.attributes` parser diagnostics.
- Key/risk/study: unlike the “long” case, trailing bytes remain after the claimed subsection boundary; the test ensures the dumper rejects inconsistent framing instead of silently resynchronizing.
