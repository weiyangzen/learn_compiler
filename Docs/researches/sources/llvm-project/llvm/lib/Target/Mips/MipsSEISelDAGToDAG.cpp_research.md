# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSEISelDAGToDAG.cpp

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSEISelDAGToDAG.cpp`
This is the heavy SE DAG selector implementation: address-mode matching helpers, DSP/MSA-specific selection, large immediate synthesis, vector-splat synthesis for MSA, intrinsic lowering (`cfcmsa`, `ctcmsa`, `ldr/str`), `_mcount` ABI fixups, post-ISel global-base-reg initialization, and a peephole that rewrites zero-producing adds to use physical zero registers. It depends on `MipsMachineFunction`, `MipsAnalyzeImmediate`, register info, SelectionDAG, and ABI/subtarget feature checks; integration-wise it bridges generic DAG nodes to MIPS machine ops, and the main risks are the volume of ISA/ABI-specific special cases plus comments that already note simplifications (for example inline-asm `R` handling and SP-implicit hacks for later FP pseudo expansion).
