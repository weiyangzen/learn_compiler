# Research: sources/llvm-project/llvm/lib/Target/Xtensa/Xtensa.td

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/Xtensa.td`
Master TableGen target description for Xtensa. It includes target-independent base definitions plus Xtensa feature, processor, register, calling-convention, and instruction files; defines `XtensaInstrInfo`, enables `RemapAllTargetPseudoPointerOperands<AR>`, and declares the asm parser, asm writer, and target object. It integrates directly into the `tablegen(...)` steps in `Xtensa/CMakeLists.txt` and drives most generated `.inc` files used across MC and codegen. Study note: this is the best high-level map of backend structure before diving into the generated or handwritten subfiles.
