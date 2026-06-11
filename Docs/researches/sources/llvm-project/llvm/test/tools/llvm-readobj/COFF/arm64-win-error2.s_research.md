# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-win-error2.s

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-win-error2.s`
Negative test for malformed unwind header sizing. The first `.xdata` word encodes an impossible `CodeWords` requirement relative to actual section size, and `llvm-readobj --unwind` is expected to abort with `LLVM ERROR: Malformed unwind data`. Integration role is boundary validation for unwind-header parsing.
