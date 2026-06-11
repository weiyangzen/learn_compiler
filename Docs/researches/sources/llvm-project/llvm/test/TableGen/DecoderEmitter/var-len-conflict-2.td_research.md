# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/var-len-conflict-2.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/var-len-conflict-2.td`
Purpose: negative test for pretty-printing variable-length decoding conflicts. Multiple 8/16/24-bit patterns overlap, and the `CHECK`s verify aligned conflict visualization. Role: keeps diagnostics readable for complex var-len conflicts. Study note: purely diagnostic, but important for backend debugging.
