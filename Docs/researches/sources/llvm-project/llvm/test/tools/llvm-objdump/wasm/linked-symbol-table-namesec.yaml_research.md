# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/linked-symbol-table-namesec.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/linked-symbol-table-namesec.yaml`
Purpose: tests that linked wasm symbol-table names come from the `name` custom section for imported/exported/local functions, globals, and data segments. Important names are `my_func_import_name`, `my_func_export_name`, `my_func_local_name`, `my_global_*`, and `my_datasegment_name`. Integration role is symbol naming across wasm namespaces; risk is precedence between export names and name-section names.
