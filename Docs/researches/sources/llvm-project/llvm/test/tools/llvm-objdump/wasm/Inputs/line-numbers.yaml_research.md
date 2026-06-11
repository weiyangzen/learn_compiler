# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/Inputs/line-numbers.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/Inputs/line-numbers.yaml`
Purpose: linked WASM fixture carrying `.debug_info`, `.debug_abbrev`, `.debug_ranges`, `.debug_line`, and `name` sections so objdump can print source lines for exported functions `foo` and `bar`. Important content is fixed binary offsets in code/custom sections. Integration role is as golden linked input for wasm line-number tests; risk is that linker/custom-section layout changes require wholesale updates.
