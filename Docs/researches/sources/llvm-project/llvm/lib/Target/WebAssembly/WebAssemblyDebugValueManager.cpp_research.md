# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyDebugValueManager.cpp

Source group: `group-006604-e5c6a7b9916c`
Grouped report: `Docs/researches/groups/group-006604-e5c6a7b9916c_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyDebugValueManager.cpp`
- Purpose: implements `WebAssemblyDebugValueManager`, a helper for moving, cloning, retargeting, or nullifying `DBG_VALUE` instructions associated with a specific defining `MachineInstr`.
- Important symbols/configuration: constructor discovers same-BB `DBG_VALUE`s for the def’s output register, stopping at the next redef. Core APIs are `sink`, `cloneSink`, `updateReg`, `replaceWithLocal`, and `removeDef`.
- Dependencies: depends on `WebAssemblyMachineFunctionInfo`, wasm target indices (`TI_LOCAL`, `TI_LOCAL_INDIRECT`), generic `MachineInstr` / `MachineRegisterInfo`, and LLVM debug metadata (`DebugVariable`).
- Integration role: shared utility for late wasm lowering passes that move or clone defs, especially when converting stack/register forms to locals; it centralizes debug-info preservation rules instead of duplicating them in every transform.
- Notable logic: `getSinkableDebugValues` filters which debug uses may move with a def. It blocks sinking if intervening `DBG_VALUE`s refer to the same logical `DebugVariable`, except for a narrow scalar-constant equivalence case (`isSameScalarConst`) that supports rematerialized/duplicated constant defs.
- Semantics preservation: `sink` moves the defining instruction, clones eligible debug values at the new site, and sets all original associated `DBG_VALUE`s to undef rather than erasing them, explicitly avoiding impossible variable-state combinations.
- Risks: the helper only handles straightforward same-BB or successor-BB sinking and explicitly does not support `DBG_VALUE_LIST`. Debug correctness relies on subtle ordering constraints and value-equivalence checks; changing rematerialization behavior can easily invalidate these assumptions.
- Study notes: read this together with `WebAssemblyExplicitLocals.cpp`; that pass uses `replaceWithLocal` at definition-removal points, while more movement-heavy transforms can use `sink` / `cloneSink`.
