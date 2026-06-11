# Research: sources/llvm-project/llvm/test/Object/Wasm/bad-data-symbol.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Wasm/bad-data-symbol.yaml`
Purpose: negative Wasm test ensuring data symbols in the linking section cannot point outside the containing data segment. Important config is one DATA segment of size 5 and a linking-section DATA symbol `foo` with `Offset: 42`; integration is `yaml2obj` piped to failing `llvm-objdump -s`. Study note: this guards bounds checking of linking metadata against segment contents.
