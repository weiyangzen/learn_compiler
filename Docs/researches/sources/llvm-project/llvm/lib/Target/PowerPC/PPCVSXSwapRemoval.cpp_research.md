# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCVSXSwapRemoval.cpp

Source group: `group-006558-33c65b9a3548`
Grouped report: `Docs/researches/groups/group-006558-33c65b9a3548_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCVSXSwapRemoval.cpp`
Defines a machine pass for little-endian VSX codegen that removes redundant `xxswapd`-style swaps around certain vector loads/stores by treating lane-permuted computations as equivalent when all operations in the web are safe.

Important symbols/configuration:
- Data model: `PPCVSXSwapEntry` records per-instruction properties such as `IsLoad`, `IsStore`, `IsSwap`, `IsSwappable`, `MentionsPhysVR`, `SpecialHandling`, `WebRejected`, `WillRemove`.
- `SHValues` enumerates special-case rewrites, notably `SH_SPLAT`, `SH_XXPERMDI`, `SH_COPYWIDEN`.
- Main pipeline: `initialize` -> `gatherVectorInstructions` -> `formWebs` -> `recordUnoptimizableWebs` -> `markSwapsForRemoval` -> `removeSwaps`.

Dependencies:
- Uses `MachineFunctionPass`, `MachineRegisterInfo`, `MachineInstrBuilder`, `DenseMap`, and `EquivalenceClasses<int>`.
- Depends on PPC opcode knowledge, register classes (`VSRC`, `VRRC`, `VSFRC`, `VSSRC`), and subtarget predicate `needsSwapsForVSXMemOps()`.

Integration role:
- Runs in machine codegen for VSX little-endian targets where memory ops naturally invert doubleword order.
- Optimizes away swap pairs around `LXVD2X`/`STXVD2X`/`LXVW4X`/`STXVW4X` when the whole def-use web is lane-insensitive or specially repairable.

Risks:
- Correctness depends on conservative rejection. Webs are rejected on physreg mentions, partial-register mentions, unknown lane-sensitive ops, or malformed load/swap/store topology.
- Uses an owning raw pointer `EC` with manual `new/delete`; comment notes this as a workaround.
- Some instructions are explicitly unsupported even when theoretically repairable; missed opportunities are expected.

Study notes:
- The pass is built around equivalence classes of machine instructions, not registers or basic blocks.
- `XXPERMDI` is overloaded here: it can represent a true swap, a splat, or a general operand-order-sensitive permutation, each with different handling.
- `removeSwaps` does not delete load/store ops; it replaces removable swap instructions with plain `COPY`.
