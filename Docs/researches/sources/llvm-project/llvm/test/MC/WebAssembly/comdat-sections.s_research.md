# Research: sources/llvm-project/llvm/test/MC/WebAssembly/comdat-sections.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/comdat-sections.s`
Purpose: tests Wasm comdat grouping for functions and custom sections. Important items are `.section ...,"G",@,name,comdat`, functions `foo`/`bar`, and duplicate `.debug_foo` custom sections; `obj2yaml` validates separate custom sections plus distinct `linking` comdat groups, including the assembler-created function section for `bar`. Risk: relies on section index ordering in the linking metadata. Study note: shows that identically named custom sections can coexist when attached to different comdats.
