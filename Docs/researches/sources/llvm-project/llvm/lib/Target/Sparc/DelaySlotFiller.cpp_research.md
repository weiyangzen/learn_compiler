# Research: sources/llvm-project/llvm/lib/Target/Sparc/DelaySlotFiller.cpp

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/DelaySlotFiller.cpp`
- Purpose: post-isel machine pass that fills SPARC architectural delay slots with a safe earlier instruction or inserts `NOP`; also folds some `restore` patterns into the preceding instruction.
- Important symbols: `Filler`, `runOnMachineBasicBlock`, `findDelayInstr`, `delayHasHazard`, `insertDefsUses`, `insertCallDefsUses`, `needsUnimp`, `tryCombineRestoreWithPrevInst`, and helpers `combineRestoreADD/OR/SETHIi`.
- Dependencies/integration: uses `SparcSubtarget` feature hooks (`insertNOPLoad`, `fixAllFDIVSQRT`, `fixTN0009`, `fixTN0013`), `MachineFunctionPass`, and SP opcode knowledge. It invalidates liveness because it reorders instructions.
- Risks: hazard analysis is strictly local and conservative; memory hazard handling is coarse (`sawLoad`/`sawStore`), opcode-range tests rely on enum ordering, and call-delay semantics are hardcoded. `needsUnimp` inserts ABI-related `UNIMP` after call sequences when a structure-return size immediate is present.
- Study notes: useful for understanding SPARC delay-slot legality rules and how LEON errata settings constrain slot filling.
