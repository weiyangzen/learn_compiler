# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/many-sections2.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/many-sections2.s`
- Purpose/integration: stress-generated x86_64 object with enough sections/symbols to force symbol section indices through `SHN_XINDEX` territory.
- Key/risk/study: the nested `.irp` loops manufacture thousands of `sec_*`/`sym_*` pairs, and the check focuses on symbol table printing of large numeric section indices as ordinary section numbers rather than reserved names.
