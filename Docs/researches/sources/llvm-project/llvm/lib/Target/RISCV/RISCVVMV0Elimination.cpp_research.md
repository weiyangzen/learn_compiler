# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVVMV0Elimination.cpp

Source group: `group-006577-9136de7d76be`
Grouped report: `Docs/researches/groups/group-006577-9136de7d76be_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVMV0Elimination.cpp`
Purpose: SSA MachineFunction pass that removes remaining virtual `vmv0`-class mask operands by materializing copies to physical `$v0` before register allocation.

Important symbols/configuration:
- Pass name/debug: `riscv-vmv0-elimination`.
- `isVMV0`: tests `MCOperandInfo.RegClass == RISCV::VMV0RegClassID`.
- `runOnMachineFunction`:
  - skips when RVV disabled.
  - in `NDEBUG` builds, asserts no inserted `$v0` copy would clobber an earlier read or live-out use.
  - scans instructions for a single `vmv0` operand, peeks through one defining copy, inserts `COPY -> $v0`, rewrites operand to physical `V0`.
  - tracks dead copies into `vmv0` and erases them.
  - recomputes reg classes for leftover virtual `vmv0` uses; only inline asm is allowed to keep them.

Dependencies:
- Uses `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, RISC-V regclass metadata, and subtarget `hasVInstructions`.
- Assumes mask operands in pseudos are represented via singleton `VMV0RegClass`.

Integration role:
- Sits between selection/optimization and register allocation.
- Prevents coalescing from creating illegal multi-use `vmv0` situations that the allocator cannot satisfy.

Risks:
- The pass intentionally hardwires physical `$v0`; scheduling freedom around mask uses is reduced.
- Assertions reveal strong CFG/live-range assumptions; if upstream changes allow `v0` clobber/live-through patterns here, this pass will need redesign.
- Only peeks through one copy, so more complex copy chains are left to generic machinery.

Study notes:
- This is a correctness/allocatability cleanup pass more than a profitability optimization.
- The key invariant is “non-inline-asm uses should not remain in `VMV0RegClass` after this pass.”
