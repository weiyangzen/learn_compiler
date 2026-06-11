# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/dynamic-table-dtnull.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/dynamic-table-dtnull.s`
- Purpose/integration: two YAML-doc tests for dumping `.dynamic` when `DT_NULL` is absent and when extra section bytes exist past the first `DT_NULL`.
- Key/risk/study: doc 1 proves `llvm-readobj/llvm-readelf` can dump a one-entry dynamic section without requiring a terminator; doc 2 proves dumping stops at the first `DT_NULL` even if the section contains additional encoded entries.
