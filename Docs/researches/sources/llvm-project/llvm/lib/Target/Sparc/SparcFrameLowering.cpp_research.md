# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcFrameLowering.cpp

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcFrameLowering.cpp`
- Purpose: implements prologue/epilogue emission, stack adjustment, frame-index addressing, and leaf-procedure register remapping.
- Important symbols: `emitSPAdjustment`, `emitPrologue`, `emitEpilogue`, `eliminateCallFramePseudoInstr`, `getFrameIndexReference`, `determineCalleeSaves`, `isLeafProc`, `remapRegsForLeafProc`.
- Dependencies/integration: uses `SparcSubtarget`, `SparcInstrInfo`, `SparcMachineFunctionInfo`, CFI builders, and SPARC ABI constants like stack bias and reserved call-frame space.
- Risks: large SP adjustments assume `%g1` is safely clobberable; leaf-proc optimization rewrites `%i*` to `%o*` and depends on no calls/FP/inline asm/use of `%sp`; stack rounding is target-handled and tightly coupled to ABI-reserved stack areas.
- Study notes: the comments explain the unusual SPARC stack-frame model well. `emitEpilogue` also preserves `%o7` across `TAIL_CALL` via `%g1`, and frame references prefer `%fp` even when a dedicated frame pointer is notionally “disabled”.
