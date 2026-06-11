# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyExplicitLocals.cpp

Source group: `group-006604-e5c6a7b9916c`
Grouped report: `Docs/researches/groups/group-006604-e5c6a7b9916c_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyExplicitLocals.cpp`
- Purpose: `WebAssemblyExplicitLocals` is the late lowering pass that converts any remaining non-stackified virtual registers into explicit wasm locals by inserting `local.get`, `local.set`, `local.tee`, and `drop` instructions.
- Important symbols/configuration: it uses `WebAssemblyFunctionInfo` stackification/local metadata, `WebAssemblyDebugValueManager` for debug updates, and helper mappings from register class to wasm opcodes (`getLocalGetOpcode`, `getLocalSetOpcode`, `getLocalTeeOpcode`, `getDropOpcode`, `typeForRegClass`). `Reg2Local` and `CurLocal` manage local-number assignment.
- Dependencies: depends on stackified-vreg tracking from earlier passes, machine register info, wasm subtarget instruction info, and debug-value management. It preserves CFG and `MachineBlockFrequencyInfo`.
- Integration role: this pass bridges the gap between LLVM machine virtual registers and wasm’s explicit local variable model after register stackification/coloring. It also finalizes `WebAssemblyFunctionInfo` local declarations via `setNumLocals` / `setLocal`.
- Notable mechanics: removes argument pseudos after recording their fixed local IDs; drops dead defs; lowers wasm `TEE_*` pseudos to `LOCAL_TEE_*`; inserts `local.set` after non-stackified defs and `local.get` before non-stackified uses; rewrites inline-asm register operands to local indices; coalesces away `COPY`.
- Debug handling: before deleting argument/tee/original defs, it updates associated debug values to local target indices via `WebAssemblyDebugValueManager`. This is a key integration point with the debug manager utility.
- Risks: correctness depends on `WebAssemblyFunctionInfo` accurately classifying stackified vregs. It also assumes all remaining explicit register operands are stackified by pass end, checked by a debug-only assertion. Late transformations that create unused stackified defs are handled by forcibly unstackifying them first.
- Study notes: read `removeFakeUses`, `findStartOfTree`, and the TEE lowering path closely; they encode wasm-specific stack/value-tree assumptions that are easy to miss.
