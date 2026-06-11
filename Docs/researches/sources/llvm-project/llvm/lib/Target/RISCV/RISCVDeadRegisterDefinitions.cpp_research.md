# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVDeadRegisterDefinitions.cpp

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVDeadRegisterDefinitions.cpp`
- Purpose: late machine pass that rewrites dead virtual register defs on side-effecting/load-store instructions to architectural zero registers, reducing useless result writes.
- Important symbols: `RISCVDeadRegisterDefinitions`, `runOnMachineFunction`, `NumDeadDefsReplaced`.
- Dependencies: `LiveIntervals`, `SlotIndexes`, live-debug/live-stack preservation, `TargetInstrInfo`, RISC-V zero-register aliases (`X0`, `X0_W`, `X0_H`, `X0_Pair`).
- Integration role: micro-optimization after instruction selection/RA analysis, leveraging dead-def flags and liveness to convert unused destinations into x0-like sinks.
- Risks: pass deliberately skips many computational instructions because some nop-like encodings are reserved as HINTs. Correctness depends on tied-operand checks, early-clobber avoidance, and register-class containment tests.
- Study notes: only dead virtual defs are rewritten, and their live intervals are explicitly removed. Visible quirk: `LiveIntervalsWrapperPass` is listed twice in analysis usage, which looks redundant.
