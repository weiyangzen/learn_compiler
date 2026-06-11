# Research: sources/llvm-project/llvm/test/Object/Wasm/linked-symbol-table.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Wasm/linked-symbol-table.yaml`
Purpose: tests Wasm symbol table rendering from exports in a linked-style module with imported function/global/memory and a defined table/global/function. Important outputs are `my_func_export`, `my_global_export`, and `my_table_export` with types `CODE`, `DATA`, and `TABLE`; integration is `yaml2obj` to `llvm-objdump -t`. Study note: it shows how export metadata gets surfaced as symbol-table entries even without an explicit linking custom section.
