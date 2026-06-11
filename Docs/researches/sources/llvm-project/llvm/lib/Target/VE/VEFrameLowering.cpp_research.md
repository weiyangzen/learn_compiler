# Research: sources/llvm-project/llvm/lib/Target/VE/VEFrameLowering.cpp

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEFrameLowering.cpp`
Purpose: VE stack-frame implementation covering prologue/epilogue, reserved call frame behavior, stack extension pseudos, frame-index addressing, and leaf-procedure classification.

Important symbols/configuration:
- Constructor sets downward-growing stack, 16-byte alignment.
- `emitPrologueInsns` / `emitEpilogueInsns` save/restore ABI-mandated frame slots for `%fp`, `%lr`, `%got`, `%plt`, `%s17`.
- `emitSPAdjustment` chooses small-immediate/add, 32-bit `lea`, or 64-bit synthesized sequence; optional runtime alignment masking uses `M1`.
- `emitSPExtend` inserts `EXTEND_STACK` and guard pseudo for later post-RA expansion.
- `emitPrologue` computes adjusted stack size, handles leaf-vs-nonleaf behavior, optional FP/BP setup, and extension.
- `emitEpilogue`, `eliminateCallFramePseudoInstr`, `getFrameIndexReference`, `hasFPImpl`, `hasBP`, `hasGOT`, `isLeafProc`, `determineCalleeSaves`.

Dependencies/integration:
- Depends on `VEInstrInfo`, `VEMachineFunctionInfo`, `VESubtarget`, frame/register info, and ABI register numbers from `VE`.
- Shapes final stack layout expected by call lowering, register spilling, and exception machinery.

Risks/study notes:
- Leaf-procedure classification is stricter than “no calls”: use of `%sp`, callee-saved regs, or frame pointer disables leaf handling.
- Dynamic-allocation + realignment combinations can hard-fail (`report_fatal_error`) if unsupported.
- Stack extension relies on later pass expansion; the pseudo sequence ordering is part of the contract.
