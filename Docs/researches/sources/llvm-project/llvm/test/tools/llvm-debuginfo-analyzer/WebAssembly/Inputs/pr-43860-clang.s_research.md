# Research: sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/Inputs/pr-43860-clang.s

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/Inputs/pr-43860-clang.s`
- Purpose/role: wasm DWARF fixture for inline-function and nested-scope debug info.
- Key content: Implements `_Z4testii`; DWARF includes abstract inline subprogram `InlineFunction`, concrete `test`, an inlined-subroutine DIE covering `.Ltmp1`..`.Ltmp4`, formal parameters, local variables, and nested lexical blocks.
- Risks/study notes: Good study case for inlined-subroutine representation in wasm objects and for abstract-origin references.
