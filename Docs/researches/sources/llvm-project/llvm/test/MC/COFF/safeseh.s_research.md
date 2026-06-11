# Research: sources/llvm-project/llvm/test/MC/COFF/safeseh.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/safeseh.s`
Purpose: checks assembler printing/quoting for `.safeseh` with backslashes in a symbol name. Integration is pretty-print/round-trip fidelity; risk is mostly escaping bugs in the streamer.
