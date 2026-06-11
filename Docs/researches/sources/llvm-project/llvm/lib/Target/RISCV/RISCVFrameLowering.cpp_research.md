# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVFrameLowering.cpp

Source group: `group-006563-b5ebb9534e34`
Grouped report: `Docs/researches/groups/group-006563-b5ebb9534e34_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVFrameLowering.cpp`
- Purpose: implements RISC-V `TargetFrameLowering` behavior for prologue/epilogue emission, frame layout, callee-save handling, CFA/CFI generation, stack probing, RVV stack objects, shrink-wrapping eligibility, and specialized interrupt/shadow-stack flows.
- Important symbols/config:
  - ABI stack alignment comes from `getABIStackAlignment`, with `ILP32E=4`, `LP64E=8`, otherwise `16`.
  - Hardcoded architectural roles: `FPReg=X8`, `SPReg=X2`, `RAReg=X1`.
  - Fixed save-order tables drive fixed spill-slot assignment and push/pop/libcall CFI: `FixedCSRFIMap`, `FixedCSRFIQCIInterruptMap`, `QCIInterruptPushAmount=96`.
  - Shadow call stack support is split between hardware (`hw-shadow-stack` + `Zimop`/`Zcmop`) and software (`Attribute::ShadowCallStack`), using `emitSCSPrologue`/`emitSCSEpilogue`.
  - SiFive interrupt-specific helpers handle `sf.mscratchcsw` swapping and preemptible CSR save/restore sequences.
- Dependencies visible here:
  - Tight coupling to `RISCVSubtarget`, `RISCVMachineFunctionInfo`, `RISCVInstrInfo`, `RISCVRegisterInfo`, `MachineFrameInfo`, `CFIInstBuilder`, DWARF CFI helpers, and `RISCVSysReg`/opcode enums.
  - Uses target-lowering hooks for stack probing: `hasInlineStackProbe`, `getStackProbeSize`.
  - RVV-specific behavior depends on scalable stack IDs, `VLENB`, and custom CFI expression building.
- Integration role:
  - This is the central PEI/frame-lowering implementation for the backend. It decides stack shape before finalization, assigns spill slots, emits concrete machine instructions for saves/restores/adjustments, and coordinates unwind metadata with unusual RISC-V features such as RVV, compressed push/pop, save/restore libcalls, QCI interrupts, and shadow call stack.
  - `spillCalleeSavedRegisters`/`restoreCalleeSavedRegisters` cooperate with earlier CSR selection and later prologue/epilogue insertion; `inlineStackProbe` expands pseudo ops emitted by allocation helpers.
- Risks / tricky areas:
  - Many paths assume one instruction per CSR spill/restore (`FIXME` comments repeated); later instruction selection changes could break iterator math.
  - Several interrupt paths explicitly say CFI is nonexistent/wrong, so unwinding/debugging correctness is fragile there.
  - `hasRVVFrameObject` intentionally over-approximates using `hasVInstructions()`, trading precision for RA stability.
  - Frame-index reference logic is complex and branchy across FP/BP/SP, realignment, RVV padding, libcall/push-pop fixed slots, and split SP adjustment; this is a high-regression area.
  - Push/pop/libcall/QCI overlap handling relies on fixed register tables and offset conventions; mismatches would silently corrupt unwind info or slot addressing.
- Study notes:
  - Read in flow order: `determineCalleeSaves` -> `assignCalleeSavedSpillSlots` -> `processFunctionBeforeFrameFinalized` -> `emitPrologue`/`emitEpilogue`.
  - Separate scalar stack size, RVV stack size, RVV padding, reserved spills, and libcall/push-pop fixed areas; the code treats them as distinct frame regions.
  - The CFI helpers for scalable vectors (`createDefCFAExpression`, `createDefCFAOffset`) are the key to understanding unwind support for RVV-addressed objects.
