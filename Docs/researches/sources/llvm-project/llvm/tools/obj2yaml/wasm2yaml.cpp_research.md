# Research: sources/llvm-project/llvm/tools/obj2yaml/wasm2yaml.cpp

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/obj2yaml/wasm2yaml.cpp`
Purpose: Wasm backend that maps each parsed section into a typed `WasmYAML::Section`, with custom handling for known custom sections.  
Important symbols/deps: `WasmDumper`, `dumpCustomSection`, `makeLimits`, `makeTable`, `dump()`; depends on `WasmObjectFile`, `ObjectYAML/WasmYAML.h`, LEB128 utilities, and YAML traits.  
Integration/risk/study notes: relocation custom sections are intentionally attached to their target sections instead of emitted standalone, and known custom sections (`dylink`, `name`, `linking`, `producers`, `target_features`) get structured YAML while unknown ones retain raw payloads; study the `linking` branch for Wasm symbol/comdat/schema semantics.
