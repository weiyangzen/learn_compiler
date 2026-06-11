# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsMulMulBugPass.cpp

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsMulMulBugPass.cpp`
Implements a late `MachineFunctionPass` for the VR4300 consecutive-multiply hardware bug by inserting `NOP` between a first FP multiply (`FMUL_*`) and a following multiply/branch/call. It requires `NoVRegs`, uses `MipsInstrInfo` plus opcode classifiers `isFirstMul`/`isSecondMulOrBranch`, and integrates as a post-RA hazard workaround; the main risk is its deliberately narrow pattern matching, which only treats FP multiply as the triggering first instruction and assumes a nop is sufficient across all affected scheduling contexts.
