# Research: sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/Inputs/pr-46466-clang.s

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/Inputs/pr-46466-clang.s`
- Purpose/role: wasm DWARF fixture for global variable/type relationships involving nested enum inside union inside struct.
- Key content: Emits global `S`, function `_Z4testv`, and DWARF for variable `S`, structure `Struct`, union `Union`, member `U`, and `test`.
- Risks/study notes: Useful for analyzer coverage of nested type ownership and global-variable location encoding in wasm.
