# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRefTypeMem2Local.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRefTypeMem2Local.cpp`
- Purpose: IR pass that moves allocas of Wasm reference types into local address space so they can lower to `local.get`/`local.set` instead of memory traffic.
- Important symbols/config: pass `WebAssemblyRefTypeMem2Local`; checks `+reference-types` target feature; creates new alloca in `WebAssembly::WASM_ADDRESS_SPACE_VAR`.
- Dependencies/integration: uses `InstVisitor`, `IRBuilder`, and manual RAUW-like replacement because address space changes make ordinary `replaceAllUsesWith` invalid.
- Risks/study notes: only `AllocaInst` is handled; other memory forms are untouched. Correctness relies on all uses tolerating the addrspace change, so this is an aggressive but localized preparation pass.
