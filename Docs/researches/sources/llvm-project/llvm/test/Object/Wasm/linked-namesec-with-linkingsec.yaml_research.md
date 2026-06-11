# Research: sources/llvm-project/llvm/test/Object/Wasm/linked-namesec-with-linkingsec.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Wasm/linked-namesec-with-linkingsec.yaml`
Purpose: verifies symbol naming precedence when both Wasm `linking` and `name` custom sections are present. Important config is a hidden FUNCTION symbol named `foo` in the linking section and a function-name entry `my_func_local_name` in the name section for a different index; `llvm-nm -P` must prefer the linking symbol name. Study note: this documents that the linker-oriented symbol table overrides debug/local naming for nm output.
