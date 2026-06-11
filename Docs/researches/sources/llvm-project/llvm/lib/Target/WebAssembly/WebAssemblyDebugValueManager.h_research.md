# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyDebugValueManager.h

Source group: `group-006604-e5c6a7b9916c`
Grouped report: `Docs/researches/groups/group-006604-e5c6a7b9916c_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyDebugValueManager.h`
- Purpose: declares the wasm-specific debug-value manager used to keep `DBG_VALUE` instructions coherent when a machine def is moved, cloned, renamed, converted to a local, or removed.
- Important symbols/configuration: private state is `Def`, collected `DbgValues`, and `CurrentReg`. Public methods are `sink`, `cloneSink`, `updateReg`, `replaceWithLocal`, and `removeDef`.
- Dependencies: lightweight interface over LLVM machine IR types plus `Register`; implementation detail is in the `.cpp`.
- Integration role: reusable utility object for other wasm backend passes that mutate defs after debug info has already been attached.
- Risks: header notes an explicit limitation: no `DBG_VALUE_LIST` handling, assumed already nullified by `NullifyDebugValueLists`.
- Study notes: the contract is centered on a single defining instruction and its associated debug users, not arbitrary variable tracking.
