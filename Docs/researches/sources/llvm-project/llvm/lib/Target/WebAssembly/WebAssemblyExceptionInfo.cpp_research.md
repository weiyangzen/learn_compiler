# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyExceptionInfo.cpp

Source group: `group-006604-e5c6a7b9916c`
Grouped report: `Docs/researches/groups/group-006604-e5c6a7b9916c_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyExceptionInfo.cpp`
- Purpose: `WebAssemblyExceptionInfo` is an analysis pass that computes nested exception regions for wasm EH at machine level, centered on EH pad blocks and their dominated catch-region blocks.
- Important symbols/configuration: `runOnMachineFunction` is active only for wasm EH functions with a personality. It requires `MachineDominatorTreeWrapperPass` and `MachineDominanceFrontierWrapperPass`. Main outputs are `BBMap` and `TopLevelExceptions`.
- Dependencies: uses dominator postorder traversal plus machine dominance frontiers to discover exception regions and subexception nesting. It also depends on `WebAssemblyUtilities.h` and target EH configuration from `MCAsmInfo`.
- Integration role: downstream passes such as CFG sorting/stackification need exception nesting analogous to loop nesting so catch regions stay contiguous and structured when emitting wasm `try`/`catch` constructs.
- Mechanics: `recalculate` first creates `WebAssemblyException` objects for EH pads in dominator-tree postorder, calls `discoverAndMapException`, then performs separate passes to fill each exception’s block set and block vector, wires parent/subexception relations, and reverses vectors to restore convenient order.
- Risks: correctness depends on dominance-frontier reasoning over machine CFG and on the assumption that a catch region is “EH pad plus dominated blocks”. Unusual CFG rewrites around EH pads could invalidate or complicate this model.
- Study notes: `discoverAndMapException` is the key routine. The later two “add blocks” passes are not redundant; they exist to populate nested exception membership after parent relations are known.
