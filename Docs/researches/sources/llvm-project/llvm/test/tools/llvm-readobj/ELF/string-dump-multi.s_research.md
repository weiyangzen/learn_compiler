# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/string-dump-multi.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/string-dump-multi.s`
- Purpose/integration: regression for multiple `-p` string-dump requests over repeated section names, mirroring the hex-dump test.
- Key/risk/study: it ensures both tools print distinct dumps for both `.a` sections and the `.b` section rather than merging same-named sections.
