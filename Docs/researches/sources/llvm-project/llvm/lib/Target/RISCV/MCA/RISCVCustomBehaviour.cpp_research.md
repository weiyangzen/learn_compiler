# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCA/RISCVCustomBehaviour.cpp

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCA/RISCVCustomBehaviour.cpp`
- Purpose: llvm-mca target-specific instrumentation and scheduling-class override logic for RISC-V, especially RVV instructions whose effective scheduling depends on `vsetvli` state.
- Important symbols: `RISCVLMULInstrument`, `RISCVSEWInstrument`, `RISCVInstrumentManager`, `createInstruments`, `getSchedClassID`, `getEEWAndEMUL`, and `VXMemOpInfo` generated table lookup.
- Dependencies: `RISCVGenSearchableTables.inc`, `RISCVVType`, target registry, debug logging, and MC-layer opcode metadata. It interprets `VSETVLI/VSETIVLI` operands to synthesize per-stream instruments that later specialize scheduling.
- Integration role: when llvm-mca sees `vsetvli`, it records LMUL/SEW instruments; later vector op scheduling can be redirected from base opcode sched classes to the correct RVV pseudo sched class based on LMUL/SEW/EEW/EMUL. This compensates for schedule distinctions not encoded directly in plain MC instructions.
- Risks: comments and predicates are slightly inconsistent: `isDataValid` comments say “Return true if not one of the valid ... strings” while the implementation returns true for valid strings. More importantly, correctness depends on exhaustive opcode classification for RVV memory forms and exact pseudo lookup coverage; new vector opcodes must be added here or MCA will under-model them.
- Study notes: `createInstruments` plus `getSchedClassID` is the key flow. Pay attention to indexed-memory handling via `getVXMemOpInfo` and inverse-pseudo lookup via `RISCVVInversePseudosTable`.
