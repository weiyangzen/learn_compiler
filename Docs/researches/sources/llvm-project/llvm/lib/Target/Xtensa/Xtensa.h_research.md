# Research: sources/llvm-project/llvm/lib/Target/Xtensa/Xtensa.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/Xtensa.h`
Top-level backend header for Xtensa codegen entry points. It exposes `createXtensaISelDag` and `initializeXtensaAsmPrinterPass`, includes the MC target descriptor, and forward-declares `XtensaTargetMachine`. It depends on `PassRegistry` and `CodeGenOptLevel`, and is the conventional shared header used by codegen-layer Xtensa components. Study note: this file marks the boundary between MC description and full LLVM codegen passes.
