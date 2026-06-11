# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXInstrInfo.cpp

Source group: `group-006542-51305c61c7c3`
Grouped report: `Docs/researches/groups/group-006542-51305c61c7c3_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXInstrInfo.cpp`
- Purpose: implements `NVPTXInstrInfo`, the target instruction-information layer used after instruction selection for register copies, branch analysis/manipulation, and limited instruction commuting support.
- Important symbols: `copyPhysReg`, `analyzeBranch`, `removeBranch`, `insertBranch`, `reverseBranchCondition`, `findCommutedOpIndices`, `commuteInstructionImpl`, plus helpers `invertPredicateBranchInstr`, `isIntegerSetp`, `isScalarFloatSetp`, `invertIntegerCmpMode`, `invertScalarFloatCmpMode`, and `invertScalarCompareInstr`.
- Dependencies: includes `NVPTXInstrInfo.h`, `NVPTX.h`, `NVPTXSubtarget.h`, and LLVM Machine* headers. It relies on generated opcodes like `NVPTX::MOV_B32_r`, `NVPTX::GOTO`, `NVPTX::CBranch`, and many `SETP_*` compare opcodes.
- Integration role: this code teaches generic LLVM CFG utilities how NVPTX branches are represented, and teaches post-isel transformations how to commute/invert compare instructions safely enough for predicate-branch users. `copyPhysReg` also establishes the per-register-class move opcode mapping.
- Risks: branch analysis only understands simple terminator shapes (`GOTO`, `CBranch`, or `CBranch` + `GOTO`), so unexpected terminators cause fallback. `copyPhysReg` hard-fails on register-class mismatch. `commuteInstructionImpl` supports only compare instructions whose users are all conditional branches; it mutates both compare mode and downstream branches, with explicit rollback if any branch inversion fails.
- Study notes: the commute logic is more semantic than syntactic. For NVPTX compare instructions, swapping operands is modeled by inverting comparison mode plus flipping consuming predicate branches, rather than emitting a new compare opcode. That is a backend-specific contract worth keeping in mind when reading optimization behavior.
