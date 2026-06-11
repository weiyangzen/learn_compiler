# Research: sources/llvm-project/llvm/test/Object/Wasm/bad-metadata-version.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Wasm/bad-metadata-version.yaml`
Purpose: negative Wasm test for unexpected linking-section metadata version. Important field is `Version: 0` in the `linking` custom section, while the checker expects version 2. Study note: a strict metadata-version gate prevents consumers from silently interpreting incompatible custom-section layouts.
