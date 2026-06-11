# Research: sources/llvm-project/llvm/lib/Target/X86/X86PreTileConfig.cpp

Source group: `group-006627-47c5a71550c5`
Grouped report: `Docs/researches/groups/group-006627-47c5a71550c5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86PreTileConfig.cpp`
- `Purpose:` machine-function pass that inserts `ldtilecfg` setup points for AMX tile-register usage under the managed-register-allocation programming model.
- `Important symbols/config:` `MIRef`, `BBInfo`, `X86PreTileConfigImpl`, `collectShapeInfo`, `hoistShapesInBB`, `isDestructiveCall`, `isAMXInstruction`, `emitErrorMsg`.
- `Dependencies:` `X86MachineFunctionInfo` (`AMXProgModel` gate), tile register classes/opcodes, `MachineLoopInfo`, `MachineRegisterInfo`, stack-frame object creation, SIMD zeroing instructions used to initialize the tile-config memory block.
- `Integration role:` analyzes AMX pseudo instructions and their shape operands, places `PLDTILECFGV` after dominating shape definitions and after destructive calls that clobber AMX state, and materializes the stack-resident tile-config payload in the entry block.
- `Behavioral highlights:` only runs for `ManagedRA`; tracks “need tile config live-in” through CFG predecessors/successors, treats loop backedges specially, may hoist shape defs within a block if safe, and emits a hard compile error if shape reachability conditions cannot be satisfied.
- `Risks:` legality depends on detailed CFG/dataflow assumptions and limited hoisting support. Cross-BB shape hoisting is explicitly not implemented, so valid-but-complex patterns may fail with an error. Call-clobber reasoning relies on regmask inspection.
- `Study notes:` read the pass in three phases: AMX/shape discovery, config-point propagation, then physical insertion plus stack-object initialization. Pair with `X86MachineFunctionInfo` for the AMX program-model contract.
