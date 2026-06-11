# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCFrameLowering.cpp

Source group: `group-006547-3704a54b826d`
Grouped report: `Docs/researches/groups/group-006547-3704a54b826d_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCFrameLowering.cpp`
- Purpose: implements PowerPC stack-frame layout, prologue/epilogue emission, callee-save handling, shrink-wrapping support, stack probing, and ABI-specific save/restore policy.
- Important symbols/configuration:
  - ABI offset helpers: `computeReturnSaveOffset`, `computeTOCSaveOffset`, `computeFramePointerSaveOffset`, `computeLinkageSize`, `computeBasePointerSaveOffset`, `computeCRSaveOffset`.
  - Frame-size logic:
    - `determineFrameLayout`, `determineFrameLayoutAndUpdate`
    - red-zone eligibility, max call frame, alignment, linkage area.
  - Frame-pointer/base-pointer decisions:
    - `needsFP`, `hasFPImpl`, `replaceFPWithRealFP`.
  - Scratch register logic:
    - `findScratchRegister`, `twoUniqueScratchRegsRequired`, `canUseAsPrologue`, `canUseAsEpilogue`.
  - Prologue/epilogue generation:
    - `emitPrologue`, `emitEpilogue`
    - handles LR/CR/TOC/FP/BP/PIC-base saves, large frames, red-zone vs non-red-zone, CFI, ROP-protection hash ops, stack update motion.
  - Stack probing:
    - `inlineStackProbe` expands `PROBED_STACKALLOC_{32,64}` into loops or repeated probe stores.
  - Callee-save pipeline:
    - `determineCalleeSaves`
    - `processFunctionBeforeFrameFinalized`
    - `assignCalleeSavedSpillSlots`
    - `spillCalleeSavedRegisters`
    - `restoreCalleeSavedRegisters`
  - Tail-call lowering support: `createTailCallBranchInstr`, `eliminateCallFramePseudoInstr`.
  - Stats/flags: `NumPESpillVSR`, `NumPEReloadVSR`, `NumPrologProbed`, hidden option `ppc-enable-pe-vector-spills`.
- Dependencies:
  - Core dependencies are `PPCSubtarget`, `PPCInstrInfo`, `PPCRegisterInfo`, `PPCFunctionInfo`, `MachineFrameInfo`, `RegScavenger`, and CFI support.
  - ABI-sensitive behavior branches on AIX vs ELF, ELFv2, PPC32 vs PPC64, SPE/VSX/P8/P9, ROP protection, inline stack probing.
- Integration role:
  - Central backend component for turning abstract frame objects and callee-save info into ABI-correct machine code.
  - Also coordinates with shrink-wrapping, register scavenging, tail-call pseudo cleanup, and optional “spill GPRs to volatile VSRs” optimization.
- Risks:
  - Extremely stateful and ABI-branchy; many correctness conditions hinge on aligned offsets, red-zone assumptions, and scratch-register availability.
  - `stackUpdateCanBeMoved` and the matching offset rewrites in CFI/save slots must stay synchronized.
  - Vector-register spill optimization uses side state (`VSRContainingGPRs`) and assumes paired save/restore discipline.
- Study notes:
  - Best read in layers: frame-size computation, prologue/epilogue emission, then callee-save assignment/placement.
  - The red-zone split and the large-frame/realigned-frame paths are the main control-flow forks.
  - This file is the clearest source for PPC ABI save-slot layout actually enforced by codegen.
