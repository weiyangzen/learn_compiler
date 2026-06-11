# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegStackify.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegStackify.cpp`
- Purpose: major late machine optimization that rewrites eligible vreg dataflow into LIFO expression-stack form, enabling stack-machine code generation with fewer locals.
- Important symbols/config: pass `WebAssemblyRegStackify`; helpers `imposeStackOrdering`, `query/queryCallee`, `getVRegDef`, `hasSingleUse`, `isSafeToMove`, `moveForSingleUse`, `rematerializeCheapDef`, `moveAndTeeForMultiUse`; internal traversal utilities `TreeWalkerState` and `CommutingState`.
- Dependencies/integration: consumes `WebAssemblyFunctionInfo` stackified state, optional `LiveIntervals` and `MachineDominatorTree` when optimizing, and `WebAssemblyDebugValueManager` to move/clone debug users while sinking defs.
- Behavior notes: walks blocks bottom-up, tries to move defs to uses, rematerialize cheap defs, or insert `TEE_*` for profitable multi-use cases; marks stackified vregs and adds implicit `VALUE_STACK` uses/defs to enforce ordering.
- Risks/study notes: correctness is heavily tied to memory/side-effect motion checks, special handling for trapping ops, multivalue defs, frame-base debug state, and inline asm exclusions. This pass is central to Wasm’s stack-machine lowering model and one of the more intricate backend stages.
