# Research: sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/Inputs/test-clang.s

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/Inputs/test-clang.s`
- Purpose/role: wasm DWARF fixture for parameters of pointer/unsigned/bool types, typedefs, lexical blocks, and local constants.
- Key content: Function `_Z3fooPKijb` with `ParamPtr`, `ParamUnsigned`, `ParamBool`, conditional block defining typedef `INTEGER` and constant `CONSTANT`, plus corresponding DWARF types and refs.
- Risks/study notes: Good basic wasm function-debug specimen with both control flow and typedef usage.
