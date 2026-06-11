# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSEInstrInfo.cpp

Source group: `group-006539-2835f69e9d05`
Grouped report: `Docs/researches/groups/group-006539-2835f69e9d05_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSEInstrInfo.cpp`
- Purpose: MIPS32/64 instruction-info implementation used after instruction selection: physical register copies, stack spill/reload opcode selection, pseudo expansion after RA, branch metadata, immediate materialization, and some FPU/HI-LO special handling.
- Important symbols/config:
  - `getUnconditionalBranch()` chooses `B/J` vs microMIPS forms, and PIC vs non-PIC.
  - `copyPhysReg()` is a large dispatch table across GPR/FPR/HI/LO/DSP/MSA/control-register classes, with special cases for r6 compare/select register-copy patterns.
  - `storeRegToStack()` / `loadRegFromStack()` map register classes to concrete spill opcodes, including MSA vector stores/loads and interrupt-specific HI/LO handling via `K0`.
  - `expandPostRAPseudo()` expands return, HI/LO pseudos, FP-int convert pseudos, `BuildPairF64`, `ExtractElementF64`, and EH return.
  - `loadImmediate()` uses `MipsAnalyzeImmediate` to synthesize constants efficiently.
- Dependencies visible here:
  - `MipsAnalyzeImmediate`, `MipsTargetMachine`, `MachineInstrBuilder`, `MachineRegisterInfo`, `TargetRegistry`, `MathExtras`.
- Integration role:
  - Sits in the post-ISel / post-RA pipeline, turning abstract machine ops into encodable instructions while respecting exact register-class and ABI constraints.
  - Supplies branch-analysis utilities used by generic machine CFG passes.
- Risks:
  - `copyPhysReg()` has many architecture- and mode-specific escape hatches; incorrect register-class detection here can silently miscompile.
  - Several FPR64/FPR32 workarounds rely on “white lie” dependencies and pattern-sensitive checks (`isWritedByFCMP`, `isOnlyReadsBySEL`) to avoid scheduler-visible hazards; this is fragile but explicitly documented.
  - Interrupt paths alter normal HI/LO spill semantics; that logic needs careful preservation if stack or CSR handling changes.
- Study notes:
  - Start with `copyPhysReg()` and `expandPostRAPseudo()`; they explain most unusual MIPS post-RA behavior.
  - The comments in `expandBuildPairF64` and `expandExtractElementF64` are important for understanding FPXX/FP64 corner cases and current backend compromises.
