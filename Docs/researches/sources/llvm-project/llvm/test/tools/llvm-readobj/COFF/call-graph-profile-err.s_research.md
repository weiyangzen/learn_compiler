# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/call-graph-profile-err.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/call-graph-profile-err.s`
Negative COFF assembly test for `.llvm.call-graph-profile` parsing. It intentionally provides only 9 bytes for a record that should be two 4-byte symbol indexes plus one 8-byte weight, and checks for a stream-short error. Integration role is malformed-section validation for `--cg-profile`.
