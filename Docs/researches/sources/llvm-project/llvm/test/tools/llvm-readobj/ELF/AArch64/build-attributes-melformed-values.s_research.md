# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-values.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/build-attributes-melformed-values.s`
- Purpose/integration: negative parser test for overflowing ULEB128 attribute values in `.ARM.attributes`.
- Key/risk/study: the trailing bytes intentionally make the final value malformed, but the surfaced error is still an invalid subsection-size condition at the computed offset; this shows parser failure can manifest at the structural boundary rather than at a tag-name layer.
