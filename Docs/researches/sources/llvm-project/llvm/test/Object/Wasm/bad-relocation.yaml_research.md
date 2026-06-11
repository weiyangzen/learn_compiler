# Research: sources/llvm-project/llvm/test/Object/Wasm/bad-relocation.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Wasm/bad-relocation.yaml`
Purpose: negative Wasm test for relocation kind/symbol-kind mismatch. Important config is a DATA section relocation `R_WASM_FUNCTION_INDEX_LEB` that targets linking symbol index 0, but symbol 0 is a DATA symbol `foo`; integration is a failing `llvm-objdump -s`. Study note: this validates semantic checks beyond mere section parsing.
