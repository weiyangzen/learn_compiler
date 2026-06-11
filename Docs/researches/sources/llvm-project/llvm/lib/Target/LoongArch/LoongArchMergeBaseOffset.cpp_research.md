# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchMergeBaseOffset.cpp

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchMergeBaseOffset.cpp`
Purpose: MI-level peephole pass that folds explicit address-offset arithmetic back into LoongArch global/TLS address materialization sequences, or into memory ops using those addresses.
Important symbols/configuration: two `detectFoldable` overloads cover PC-relative global/CPI/block-address sequences and TLS local-exec sequences; `detectAndFoldOffset`, `foldOffset`, `foldLargeOffset`, and `foldIntoMemoryOps` implement transformations; pass requires SSA and preserves CFG.
Dependencies: `MachineRegisterInfo` one-use analysis, `LoongArchII` target flags, `LoongArchInstrInfo`, target/subtarget code-model assumptions, inline asm operand flag parsing.
Integration role: runs pre-regalloc from `LoongArchTargetMachine.cpp`; shrinks address setup sequences, can rewrite loads/stores to indexed forms (`*X`) for large offsets, and strips relax flags when transformed sequences are no longer linker-relaxable.
Risks: one-use assumptions are strict and central; incorrect reuse detection would be unsafe. `foldIntoMemoryOps` rewrites inline asm memory operands and normal memory ops differently, which is fragile. Large-offset folding depends on reconstructing constants from instruction chains with exact opcode forms.
Study notes: read the comments before each detector; they are unusually precise and effectively define the accepted mini-IR patterns and safety conditions.
