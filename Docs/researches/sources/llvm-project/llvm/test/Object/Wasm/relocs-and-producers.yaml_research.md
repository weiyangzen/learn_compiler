# Research: sources/llvm-project/llvm/test/Object/Wasm/relocs-and-producers.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Wasm/relocs-and-producers.yaml`
Purpose: regression test for Wasm section-order validation, specifically allowing relocation sections to appear after the `producers` custom section as emitted by `yaml2obj`. Important config is a CODE section with relocations, a `linking` custom section carrying symbol `foo`, and a `producers` section naming `clang 9.0.0`. Study note: the semantic point is parser tolerance for valid-but-unexpected custom-section ordering.
