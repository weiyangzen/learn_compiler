# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyNullifyDebugValueLists.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyNullifyDebugValueLists.cpp`
- Purpose: temporary machine pass that degrades `DBG_VALUE_LIST` instructions to undefined debug values because the backend cannot represent them correctly yet.
- Important symbols/config: pass `WebAssemblyNullifyDebugValueLists`; checks `TargetOpcode::DBG_VALUE_LIST`; uses `MI.setDebugValueUndef()`.
- Dependencies/integration: sits in debug-info pipeline before `WebAssemblyDebugValueManager` would otherwise mishandle list-valued debug locations.
- Risks/study notes: deliberately loses debug precision, causing values to appear “optimized out”. This is a stopgap tied to LLVM issue `#49705`.
