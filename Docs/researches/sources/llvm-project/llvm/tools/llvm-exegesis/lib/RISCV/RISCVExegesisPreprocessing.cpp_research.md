# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/RISCVExegesisPreprocessing.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/RISCVExegesisPreprocessing.cpp`
- Purpose: early machine pass that rewrites physical AVL operands used by vector instructions into virtual registers before later insertion/allocation passes.
- Important symbols:
  - `processAVLOperand()` checks `RISCVII::hasVLOp`, then replaces physical VL reg uses with a fresh virtual GPR.
  - `runOnMachineFunction()` only runs when vector instructions are enabled.
- Dependencies: RISCV subtarget/register info, machine pass infrastructure.
- Integration role: prepares vector pseudos for later VSETVLI and register-allocation machinery.
- Risks: assumes the physical AVL register effectively has a single definition, as stated in the comment.
