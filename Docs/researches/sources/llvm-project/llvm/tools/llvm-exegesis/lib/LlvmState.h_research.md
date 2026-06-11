# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/LlvmState.h

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/LlvmState.h`
- Purpose: public interface for the shared LLVM target state container.
- Important symbols:
  - Accessors for `TargetMachine`, `ExegesisTarget`, `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, `RATC`, `InstructionsCache`, `PfmCounters`.
  - `getRegisterNumberFromName()`.
  - global `kNoRegister = "%noreg"`.
- Integration role: canonical dependency injection object for target-aware exegesis code.
