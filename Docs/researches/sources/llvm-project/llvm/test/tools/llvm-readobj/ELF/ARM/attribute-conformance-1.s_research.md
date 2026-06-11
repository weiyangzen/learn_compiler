# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-conformance-1.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-conformance-1.s`
- Purpose/integration: string-valued ARM `Tag_conformance` dump test, checked through both `--arch-specific` and `-A`.
- Key/risk/study: the payload is the literal string `"0"`; unlike numeric tags, the dumper prints only `TagName` and `Value`, so this is mostly a string-attribute formatting regression.
