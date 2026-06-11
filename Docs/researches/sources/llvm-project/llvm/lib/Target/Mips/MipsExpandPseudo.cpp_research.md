# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsExpandPseudo.cpp

Source group: `group-006534-5db26569cb3c`
Grouped report: `Docs/researches/groups/group-006534-5db26569cb3c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsExpandPseudo.cpp`
- Purpose: `MipsExpandPseudo` is a post-RA pass that expands atomic pseudos into explicit LL/SC retry loops so later scheduling does not insert spills or stores between load-linked/store-conditional pairs.
- Important symbols/config: expansion entrypoints are `expandAtomicCmpSwap*` and `expandAtomicBinOp*`; opcode selection branches on microMIPS, MIPS32r6/MIPS64r6, pointer width, and available conditional-move/select instructions; subword ops use masks/shifts/sign-extension helpers and may create extra blocks when `MOVN/MOVZ`-style support is unavailable.
- Dependencies/integration/risks: heavy `MachineBasicBlock` surgery via `CreateMachineBasicBlock`, `splice`, successor transfer, and `computeAndAddLiveIns`; only atomic pseudos are handled in `expandMI`, and modified CFGs are renumbered afterward. Main risks are correctness around scratch-register operands encoded in the pseudos, live-in reconstruction after splitting, and the manual trimming of trailing kill/dead operands for min/max forms.
