# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/line-numbers.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/wasm/line-numbers.s`
Purpose: source-side wasm line-number test for both object and linked output. It defines `foo` and `bar` with explicit `.functype` bodies; run lines assemble with `-g`, then link via the YAML fixture from the previous file. Integration role is end-to-end DWARF line rendering for wasm; risk is absolute code offsets in the linked case.
