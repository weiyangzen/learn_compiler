# Research: sources/llvm-project/llvm/lib/Target/Mips/MicroMipsSizeReduction.cpp

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsSizeReduction.cpp`
- Purpose: post-isel `MachineFunctionPass` that rewrites eligible microMIPS instructions into smaller encodings, or combines adjacent pairs into one instruction.
- Important symbols/configuration: `ReduceEntry`, `ReduceTable`, `OperandTransfer`, `ReduceType`, helpers like `ReduceXWtoXWSP`, `ReduceXWtoXWP`, `ReduceMoveToMovep`, `ReduceXORtoXOR16`; `NumReduced` statistic; pass name/debug type `micromips-reduce-size`.
- Dependencies: uses `MipsInstrInfo`, `MipsSubtarget`, machine IR APIs, and concrete opcode names from generated MIPS enums; transformation validity is tied directly to encodings defined in the TableGen files.
- Integration role: a late size-optimization pass for microMIPS32r2/non-r6 only; it scans each MBB, skips bundles/transients, consults `ReduceTable` via `equal_range`, and mutates or replaces instructions in place.
- Risks: table ordering is mandatory for `equal_range`; several transforms assume exact operand positions and adjacent instruction layout; pair-combining only looks at the next instruction and ignores broader scheduling/aliasing context; hardcoded register admissibility (`ConsecutiveRegisters`, MOVEP allowed sets) can become stale if ISA modeling changes.
- Study notes: the table is the real control plane; read each `ReduceEntry` with its helper. `ReplaceInstruction` is the core mutator and shows exactly how operands are reassembled.
