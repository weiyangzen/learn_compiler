# Research: sources/llvm-project/llvm/lib/Target/X86/X86InsertX87Wait.cpp

Source group: `group-006619-12e0e80e9335`
Grouped report: `Docs/researches/groups/group-006619-12e0e80e9335_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InsertX87Wait.cpp`
- Purpose: strict-FP MIR pass that inserts `WAIT` after x87 instructions when needed to synchronize pending x87 exceptions.
- Important symbols/config:
  - Only active when the function has `Attribute::StrictFP`.
  - `isX87ControlInstruction` filters out x87 control ops that should not get an inserted wait.
  - `isX87NonWaitingControlInstruction` identifies special control instructions that themselves do not perform wait behavior, affecting lookahead logic.
  - `insertWaitInstruction` scans each MBB and inserts `WAIT` after x87 instructions that may raise FP exceptions or touch memory, unless the next x87 instruction already provides the needed synchronization.
- Dependencies: `X86::isX87Instruction`, x87 opcode tables, machine instruction flags like `mayRaiseFPException()` / `mayLoadOrStore()`, and MIR building.
- Integration role: post-isel correctness pass for strict floating-point semantics on x87 code paths; it compensates for x87’s deferred-exception behavior.
- Risks:
  - The decision is opcode- and adjacency-based; if an instruction’s exception/wait behavior is misclassified, strict-FP semantics can drift.
  - It only examines the immediate next instruction in the same block; any more complex scheduling assumptions would need to be preserved by pass ordering.
- Study notes: this file is narrowly scoped and mostly policy-driven. The key thing to learn is which x87 instructions are treated as synchronizing versus non-waiting control operations.
