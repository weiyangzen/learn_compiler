# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kSubtarget.cpp

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kSubtarget.cpp`
Constructs per-subtarget state and classifies relocation/code-model behavior. Key pieces are CPU selection defaulting to `M68000`, creation of SelectionDAG/GlobalISel components, `initializeSubtargetDependencies`, and the family of `classify*Reference` methods plus `getJumpTableEncoding`. Integration role is central: relocation flags chosen here flow into lowering, MC lowering, object writing, and PIC global-base setup; risks are policy-heavy comments with partial implementation, assumptions about old-vs-new ISA displacement reach, and some extern globals (`FixGlobalBaseReg`) not shown in this subset.
