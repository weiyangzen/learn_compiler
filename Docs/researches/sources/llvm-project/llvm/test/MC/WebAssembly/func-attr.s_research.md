# Research: sources/llvm-project/llvm/test/MC/WebAssembly/func-attr.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/func-attr.s`
Purpose: validates function-index relocations inside a custom metadata section. Key symbols are function `foo` and custom section `.custom_section.llvm.func_attr.custom0`; `foo@FUNCINDEX` must print unchanged and become `R_WASM_FUNCTION_INDEX_I32` in the custom section payload. Risk: depends on custom-section naming normalization (`llvm.func_attr.custom0`). Study note: this is a compact example of non-code metadata pointing at functions by index rather than address.
