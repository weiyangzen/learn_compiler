# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsInstrInfo.cpp

Source group: `group-006536-1aeb971ac8bd`
Grouped report: `Docs/researches/groups/group-006536-1aeb971ac8bd_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstrInfo.cpp`
Purpose: C++ implementation of `TargetInstrInfo` behavior for MIPS after TableGen-generated opcodes/descriptors exist. It handles nop creation, branch analysis/insertion/removal, hazard reasoning, compact-branch rewriting, instruction verification, and some debug/value-tracking helpers.

Important symbols/configuration:
- Construction/dispatch: `MipsInstrInfo::create`, ctor stores `Subtarget` and `UncondBrOpc`.
- NOP helpers: `getNop`, `insertNoop`, `insertNop`; `insertNop` chooses `SLL`, `SLL_MM`, or `SLL_MMR6` based on subtarget mode.
- Branch pipeline: `AnalyzeCondBr`, `analyzeBranch` overloads, `BuildCondBr`, `insertBranch`, `removeBranch`, `reverseBranchCondition`.
- Compact branch logic: `isBranchOffsetInRange`, `getEquivalentCompactForm`, `genInstrWithNewOpc`.
- Hazard/delay-slot helpers: `SafeAfterMflo`, `SafeInForbiddenSlot`, `SafeInFPUDelaySlot`, `SafeInLoadDelaySlot`, `HasForbiddenSlot`, `HasFPUDelaySlot`, `HasLoadDelaySlot`.
- Verification/value tracking: `verifyInstruction`, `describeLoadedValue`, `isAddImmediate`, plus serializable target-flag support.

Dependencies/integration:
- Depends on generated opcodes/descriptors from `MipsGenInstrInfo.inc` and TSFlags defined by TableGen in `MipsInstrFormats.td`.
- Hazard logic hardcodes opcodes generated from `.td` files, especially FP opcodes from `MipsInstrFPU.td`.
- Subtarget feature queries drive mode-specific behavior: MIPS16 exclusion, microMIPS, MIPS32r6 compact branches, indirect-jump hazards.

Risks:
- Many correctness decisions are opcode-enumeration-based rather than property-driven; adding new delay-slot-sensitive or compact branch opcodes requires manual updates.
- `getEquivalentCompactForm` has subtle architectural constraints, e.g. MIPSr6 forbids both operands being zero on some compact branches.
- `verifyInstruction` only checks selected instructions (`ext/ins`, some indirect jumps); other malformed operand combinations depend on earlier validation layers.
- `genInstrWithNewOpc` rewrites operands for zero-register compact forms and special JI*C/JIALC forms; this is an easy place for operand-order or implicit-op bugs.

Study notes:
- Read alongside `MipsInstrInfo.h` first, then follow branch analysis, then compact-form rewriting, then hazard logic.
- The file shows which TableGen properties are consumed in practice: `isUnconditionalBranch`, `isCommutable`, `TSFlags`, opcode IDs, implicit ops, memrefs.
- `describeLoadedValue`/`isAddImmediate` are smaller but useful for LLVM’s debug/value tracking and deserve attention if investigating param value reconstruction.
