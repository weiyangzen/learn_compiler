# Research: sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/Inputs/test.cpp

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/Inputs/test.cpp`
- Purpose/role: Source counterpart for the previous wasm debug fixture.
- Key content: `using INTPTR = const int *;` then `foo(INTPTR, unsigned, bool)` returns a local constant when the bool is true, else returns the unsigned argument.
- Risks/study notes: Simple source whose main value is typedef and lexical-block emission.
