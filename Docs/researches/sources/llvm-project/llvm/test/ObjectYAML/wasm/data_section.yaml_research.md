# Research: sources/llvm-project/llvm/test/ObjectYAML/wasm/data_section.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/wasm/data_section.yaml`
Purpose: cover active, passive, and memory-indexed data segments plus data relocations. Important symbols are `InitFlags` variants `0/1/2`, `Offset` expressions, `MemoryIndex`, `SectionOffset`, and `R_WASM_MEMORY_ADDR_I32` relocations. Study note: good reference for how `obj2yaml` enriches emitted YAML with computed `SectionOffset`.
