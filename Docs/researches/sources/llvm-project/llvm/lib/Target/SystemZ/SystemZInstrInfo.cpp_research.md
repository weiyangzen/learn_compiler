# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrInfo.cpp

Source group: `group-006593-ee5b811dec80`
Grouped report: `Docs/researches/groups/group-006593-ee5b811dec80_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrInfo.cpp`

Implements `SystemZInstrInfo`, the concrete `TargetInstrInfo` for LLVM’s SystemZ backend. This is the runtime policy layer that interprets TableGen-generated opcodes/descriptors and performs post-isel/post-RA transformations, branch analysis, register copies, stack-slot recognition, immediate folding, memory folding, predication, and instruction verification.

Important symbols and logic:
- `SystemZInstrInfo::SystemZInstrInfo`, `anchor()`: standard generated-instr-info setup with owned `SystemZRegisterInfo` and `SystemZSubtarget`.
- Pseudo expansion helpers: `splitMove`, `splitAdjDynAlloc`, `expandRIPseudo`, `expandRIEPseudo`, `expandRXYPseudo`, `expandLOCPseudo`, `expandZExtPseudo`, `expandLoadStackGuard`.
- Post-RA lowering entrypoint: `expandPostRAPseudo`, which maps many `*Mux`, `L128/ST128`, `ADJDYNALLOC`, and `LOAD_STACK_GUARD` pseudos to real instructions.
- Branch/control-flow hooks: `analyzeBranch`, `insertBranch`, `removeBranch`, `reverseBranchCondition`, `getBranchInfo`, `prepareCompareSwapOperands`.
- Select/predication hooks: `canInsertSelect`, `insertSelect`, `isPredicable`, `PredicateInstruction`, profitability heuristics for if-conversion.
- Register and stack utilities: `copyPhysReg`, `storeRegToStackSlot`, `loadRegFromStackSlot`, `isLoadFromStackSlot*`, `isStoreToStackSlot*`, `isStackSlotCopy`.
- Peephole/combine support: `foldImmediate`, `convertToThreeAddress`, `foldMemoryOperandImpl` overloads, `isAssociativeAndCommutative`, `getInverseOpcode`, `getLoadAndTest`, `getLoadAndTrap`, `getFusedCompare`.
- Encoding/ABI-sensitive helpers: `getOpcodeForOffset`, `getLoadStoreOpcodes`, `getInstSizeInBytes`, `loadImmediate`, `verifyInstruction`, `getSerializableDirectMachineOperandTargetFlags`, `getNop`.
- Local helpers carry subtle invariants: `allOnes`, `interpretAndImmediate`, `transferDeadCC`, `transferMIFlag`, `isSimpleBD12Move`.

Dependencies and integration:
- Depends heavily on LLVM CodeGen state: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineFrameInfo`, `MachineRegisterInfo`, `LiveVariables`, `LiveIntervals`, `VirtRegMap`, `MachineMemOperand`.
- Uses target-specific metadata from generated instruction descriptors (`TSFlags`) and helper APIs in `SystemZ`, `SystemZII`, and `SystemZRegisterInfo`.
- Integrates directly with register allocation, post-RA pseudo expansion, branch folding, peephole optimization, machine combiner, if-conversion, and stack-frame lowering.

Risks and edge cases:
- Condition-code liveness is a recurring hazard. Several transforms guard or transfer dead/live CC state explicitly; regressions here can silently miscompile branches/traps/selects.
- `splitMove` and `copyPhysReg` depend on correct subregister and kill/undef handling for GR128/FP128/VR128 moves; bad flag propagation can corrupt liveness.
- `foldMemoryOperandImpl` is dense and highly legality-sensitive: frame size, access width, volatile/atomic memory, VRM mappings, compare commuting, and fused FP constraints all matter.
- `getOpcodeForOffset` embeds displacement-range and physical-register-class fallback logic; wrong selection breaks encoding or picks FP opcodes for vector-allocated physregs incorrectly.
- `prepareCompareSwapOperands` rewrites all downstream CC-mask users and assumes they can be fully discovered within/local-to liveness rules.

Study notes:
- Read `expandPostRAPseudo`, `copyPhysReg`, and both `foldMemoryOperandImpl` overloads first; they expose most backend-specific policy.
- Track how `TSFlags` from `.td` definitions drive runtime behavior (`SimpleBDXLoad`, `Has20BitOffset`, `CCMaskFirst`, `Is128Bit`, etc.).
- Watch how this file distinguishes pre- and post-frame-index-elimination stack-slot queries.
