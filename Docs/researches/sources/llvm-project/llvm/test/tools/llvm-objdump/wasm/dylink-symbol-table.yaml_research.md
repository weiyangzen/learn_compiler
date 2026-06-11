# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/dylink-symbol-table.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/dylink-symbol-table.yaml`
Purpose: checks symbol-table printing for a `dylink.0` WebAssembly binary with imported/exported functions/globals and a weak export. Important names are `my_func_export`, `my_global_export`, and `weak_var`; `dylink.0` carries `ExportInfo` with `BINDING_WEAK`. Integration role is wasm symbol classification across CODE/DATA/GLOBAL; risk is name/source precedence.
