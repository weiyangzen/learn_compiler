# Research: sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/Inputs/pr-44884-clang.s

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/Inputs/pr-44884-clang.s`
- Purpose/role: wasm DWARF fixture for multiple functions, typedefs, nested lexical blocks, and compile-unit `DW_AT_ranges`.
- Key content: Functions `_Z3barf` and `_Z3fooc`; debug info models parameters, locals `Value`/`Added`, typedefs `INT` and `FLOAT`, and a CU-level `.debug_ranges` covering both functions.
- Risks/study notes: Good specimen for old-style `.debug_ranges` in wasm and for signed/unsigned/float type mix in debug metadata.
