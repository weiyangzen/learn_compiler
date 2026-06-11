# Research: sources/llvm-project/llvm/tools/llvm-readobj/WasmDumper.cpp

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/WasmDumper.cpp`
- Purpose: WebAssembly-specific dumper for file headers, sections, relocations, and symbols.
- Key symbols/config: `EnumEntry` tables for wasm symbol/section/flag names; `WasmDumper`; `printSectionHeaders` special-cases custom/linking, data, and memory sections; reloc output is controlled by `opts::ExpandRelocs`.
- Integration, risks, study notes: depends on `WasmObjectFile` and `wasm` relocation/section data. `printUnwindInfo`, `printStackMap`, and dynamic symbols are unreachable/unimplemented, and the memory-section path prints `MaxPages` from `WasmSec.Offset` instead of the memory descriptor, which looks like a real bug.
