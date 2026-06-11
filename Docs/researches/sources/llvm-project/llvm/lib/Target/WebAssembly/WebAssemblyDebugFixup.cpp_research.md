# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyDebugFixup.cpp

Source group: `group-006604-e5c6a7b9916c`
Grouped report: `Docs/researches/groups/group-006604-e5c6a7b9916c_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyDebugFixup.cpp`
- Purpose: `WebAssemblyDebugFixup` repairs debug info after register stackification by converting `DBG_VALUE` operands that still reference stackified vregs into stack-relative target indices, and by terminating variable locations when stack values are popped.
- Important symbols/configuration: it relies on `WebAssemblyFunctionInfo::isVRegStackified`, target indices like `WebAssembly::TI_OPERAND_STACK`, and emits wasm `DBG_VALUE` pseudos. `setDanglingDebugValuesUndef` converts any remaining register-based debug values to undef at pass end.
- Dependencies: uses `WebAssemblyMachineFunctionInfo`, `WebAssemblySubtarget`, wasm MC target descriptions, and machine instruction building. The pass preserves CFG.
- Integration role: this is a late debug-only repair layer so earlier stackifying passes do not all need to track dynamic wasm value-stack depth for debug operands.
- Mechanics: it models the wasm operand stack with a local `Stack` vector of `{Reg, DebugValue}`. Stackified defs push, stackified uses pop, and when a popped value had an associated `DBG_VALUE`, the pass inserts a `$noreg` `DBG_VALUE` after the consuming instruction to end the variable location.
- Risks: the algorithm asserts that the stack is empty at BB end, so it assumes stackified lifetimes are BB-local in the form seen here. Missed transformations earlier in the pipeline turn into “optimized out” via undef, which is safe but can hide richer debug info loss.
- Study notes: the most important behavior is not just rewriting to stack-relative operands, but also inserting terminating undef `DBG_VALUE`s on pops to preserve variable lifetime semantics.
