# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430ISelDAGToDAG.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430ISelDAGToDAG.cpp`
Custom DAG-to-DAG instruction selector with notable address-mode matching, inline-asm memory selection, frame-index lowering to `ADDframe`, and post-increment load/arithmetic fusion (`MOV*rp`, `ADD*rp`, etc.). Integration role is turning legalized DAG nodes into MSP430-specific machine nodes before scheduling; main risks are address-matcher backtracking subtleties and keeping custom cases consistent with TableGen patterns and pointer width conventions.
