# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.h

Source group: `group-006624-aad0781c88fd`
Grouped report: `Docs/researches/groups/group-006624-aad0781c88fd_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.h`
- Purpose: C++ interface for X86’s `TargetInstrInfo` specialization. It exposes the backend’s instruction semantics layer used after TableGen generation: branch analysis, stack-slot detection, rematerialization, memory folding/unfolding, commuting, outlining, execution domains, machine combiner hooks, and verification.
- Important symbols:
  - Top-level helpers for condition-code mapping: `getX86ConditionCode`, `getCondFromMI`, `GetOppositeBranchCondition`, `getVPCMPImmForCond`, swapped-immediate helpers, and CCMP helpers.
  - Inline relocation/address helpers: `isGlobalStubReference`, `isGlobalRelativeToPICBase`, `isLeaMem`, `isMem`, `isAddMemInstrWithRelocation`, `isMemInstrWithGOTPCREL`.
  - `X86InstrInfo` methods show the major integration points: `analyzeBranch`, `convertToThreeAddress`, `foldMemoryOperandImpl`, `copyPhysReg`, `expandPostRAPseudo`, `reverseBranchCondition`, `getExecutionDomain`, `getMachineCombinerPatterns`, `verifyInstruction`.
  - APX/modern-X86 visible hooks: NF/non-ND opcode queries, EVEX/VEX/legacy asm comment flags, machine-combiner pattern `DPWSSD`.
- Dependencies: generated `X86GenInstrInfo.inc`, `X86RegisterInfo`, `X86InstrFMA3Info`, `X86BaseInfo`, LLVM machine IR classes (`MachineInstr`, `MachineBasicBlock`, `SelectionDAG`, `VirtRegMap`, `LiveIntervals`).
- Integration role: this header is the C++ consumer-facing contract for the `.td` instruction database. Many methods depend on operand numbering, TSFlags, register classes, and opcode families generated from TableGen.
- Risks:
  - Inline memory predicates assume fixed operand layouts (`AddrBaseReg`, `AddrScaleAmt`, etc.); any operand-shape drift in `.td` files can silently break analyses/folding.
  - Relocation helpers hardcode opcode/target-flag lists and must stay synchronized with evolving opcode variants (`_ND`, `_NF`, EVEX promotions).
  - Many methods are feature-sensitive (`NDD`, EVEX, outlining, machine combiner), so wrong opcode-family classification can cause miscompiles instead of obvious build failures.
- Study notes: read the corresponding `.cpp` for `analyzeBranch`, `foldMemoryOperandImpl`, `convertToThreeAddress`, and combiner code; those are the main consumers of the instruction metadata declared in this subset.
