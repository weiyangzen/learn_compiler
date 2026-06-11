# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/LlvmState.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/LlvmState.cpp`
- Purpose: creates and caches LLVM target state used throughout exegesis.
- Important symbols:
  - `LLVMState::Create()` resolves triple/CPU, validates target/subtarget, creates `TargetMachine`, chooses `ExegesisTarget`, and selects real vs dummy perf counters.
  - Constructor builds reserved-register set, `RegisterAliasingTrackerCache`, `InstructionsCache`, opcode-name map, and register-name map.
  - `createTargetMachine()` clones a target machine for isolated use.
  - `canAssemble()` probes whether an `MCInst` can be encoded.
- Dependencies: `Target`, `RegisterAliasing`, LLVM target registry/parser/code emitter APIs.
- Integration role: foundational context object passed nearly everywhere.
- Risks:
  - Cross-compilation with `-mcpu=native` is explicitly rejected.
  - Register/opcode maps store `StringRef` keys backed by LLVM target metadata; safe here only because target objects outlive the maps.
- Study notes: target-specific unavailable registers are merged into reserved regs here, affecting all later register allocation/randomization.
