# Research: sources/llvm-project/llvm/test/tools/gold/X86/multiple-data.s

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/gold/X86/multiple-data.s`
Assembly half of a section-ordering test: `_start` references `pat`, `dipsy`, and `tin`, while the RUN lines combine it with LTO bitcode and a section-ordering file. The important integration role is verifying that gold honors section ordering across native and LTO-produced data symbols.
