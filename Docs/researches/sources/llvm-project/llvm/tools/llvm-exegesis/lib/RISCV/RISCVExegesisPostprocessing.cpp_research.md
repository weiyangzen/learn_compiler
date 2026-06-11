# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/RISCVExegesisPostprocessing.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/RISCVExegesisPostprocessing.cpp`
- Purpose: late machine pass replacing some virtual operands in VSETVL/FRM-related pseudos with physical GPRs.
- Important symbols:
  - `allocateGPRRegister()` chooses an unused allocatable caller-saved-ish GPR, falling back to `X5`.
  - `processVSETVL()` fixes AVL and result operands.
  - `processWriteFRM()` fixes FRM dest regs.
  - `runOnMachineFunction()` applies transforms and clears remaining virtual regs if changed.
- Dependencies: `MachineFunctionPass`, `MachineRegisterInfo`, RISCV opcode/register-class metadata.
- Integration role: cleans up exegesis-generated pseudo sequences so final code can assemble.
- Risks: allocator is intentionally simplistic and global-function-local, not liveness-aware.
