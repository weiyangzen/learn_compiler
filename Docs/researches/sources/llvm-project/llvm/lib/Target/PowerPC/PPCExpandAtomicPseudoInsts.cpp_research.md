# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCExpandAtomicPseudoInsts.cpp

Source group: `group-006547-3704a54b826d`
Grouped report: `Docs/researches/groups/group-006547-3704a54b826d_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCExpandAtomicPseudoInsts.cpp`
- Purpose: expands post-RA 128-bit atomic pseudos into explicit LL/SC control-flow loops so register allocation treats the loop as a fixed blob and avoids spills inside it.
- Important symbols:
  - `PPCExpandAtomicPseudo::expandMI`: dispatches pseudos.
  - `expandAtomicRMW128`: lowers `ATOMIC_*_I128` RMW ops using `LQARX` + arithmetic/logical ops + `STQCX` + retry-on-CR0-ne.
  - `expandAtomicCmpSwap128`: lowers `ATOMIC_CMP_SWAP_I128` into compare loop plus store-conditional retry path.
  - `PairedCopy(...)`: helper for safe 128-bit two-register moves, including swap cases via XOR-swap.
  - `BUILD_QUADWORD`: pseudo expanded into paired subregister copies.
- Dependencies/configuration:
  - Uses `PPCInstrInfo`, `PPCRegisterInfo`, subregisters `sub_gp8_x0`/`sub_gp8_x1`, and `fullyRecomputeLiveIns` after CFG surgery.
  - Registered as `PowerPC Expand Atomic`; runs on machine IR after physical regs exist.
- Integration role:
  - Bridges IR/legalized atomic pseudos to concrete PowerPC quadword atomic sequences, creating `LoopMBB`/`ExitMBB` or `LoopCmpMBB`/`CmpSuccMBB`/`ExitMBB` blocks and transferring original successors/PHIs.
- Risks:
  - Hard-coded for 128-bit forms only; unsupported opcode reaches `llvm_unreachable`.
  - Correctness depends on CR0 semantics from `STQCX`/`OR8_rec` and on live-in recomputation after block splitting.
- Study notes:
  - The operand contract is positional and worth tracing carefully: destination old value, scratch quadword, address regs, then compare/new/increment halves.
  - This file is a good example of late pseudo expansion that builds whole CFG fragments rather than replacing one instruction with a flat sequence.
