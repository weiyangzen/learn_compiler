# Research: sources/llvm-project/llvm/utils/gn/secondary/lld/wasm/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lld/wasm/BUILD.gn`
Builds the WebAssembly backend as `lldWasm`, with generated options and the expected driver/input/output/symbol source split. Integration is the same as other backends: linked into `lld`; the dependency set is lighter than ELF/COFF, reflecting the narrower object-format/tooling surface.
