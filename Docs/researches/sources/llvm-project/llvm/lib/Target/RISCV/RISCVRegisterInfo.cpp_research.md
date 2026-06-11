# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVRegisterInfo.cpp

Source group: `group-006573-1a04bdb64304`
Grouped report: `Docs/researches/groups/group-006573-1a04bdb64304_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVRegisterInfo.cpp`
- Purpose/integration: core `TargetRegisterInfo` implementation for RISC-V, covering CSR masks, reserved registers, frame-index elimination, stack-pointer adjustment, RVV spill lowering, debug offset encoding, and regalloc hints.
- Key symbols/config: hidden flags `riscv-disable-cost-per-use` and `riscv-disable-regalloc-hints`; constructor seeds return-address register `X1`; major entry points include `getCalleeSavedRegs()`, `getReservedRegs()`, `adjustReg()`, `eliminateFrameIndex()`, `needsFrameBaseReg()`, `getRegAllocationHints()`, `updateRegAllocHint()`, `findVRegWithEncoding()`.
- Core logic/deps: ABI/calling-conv aware CSR selection handles `GHC`, `PreserveMost`, interrupt handlers, vector-call, RVE, and floating/vector variants. `adjustReg()` materializes fixed and scalable stack offsets with special handling for VLENB, Zba shNadd, vendor `QC_E_ADDI`, and alignment-preserving split ADDIs. `lowerSegmentSpillReload()` expands synthetic RVV tuple spills/reloads into whole-register ops. `eliminateFrameIndex()` folds 12-bit offsets where legal, otherwise synthesizes address materialization and special-cases RVV spill pseudos.
- Regalloc/compression notes: reserved-register logic includes user-reserved regs, constant physregs, stack/frame/base pointers, vector CSRs, FP env regs, Graal reservations, shadow stack, and XSfmmbase tiles. `getRegAllocationHints()` adds pairing hints for Zilsd and compression/fusion-oriented two-address hints, keyed off concrete opcode patterns and physical-register classes.
- Risks/study notes: this file is densely coupled to TableGen-generated classes and subtarget feature bits; many paths depend on precise opcode semantics and immediate ranges. Frame lowering correctness, RVV scalable offsets, and liveness/kill flag handling are the highest-risk areas. The use of many target-specific heuristics means small changes can shift code size or scheduling quality broadly.
