# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-conformance-2.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/attribute-conformance-2.s`
- Purpose/integration: companion conformance-string test using a longer, nonnumeric payload.
- Key/risk/study: the unusual string `A.long--non numeric oddity...!!` is intentional stress for raw string preservation and quoting, not semantic validation.
