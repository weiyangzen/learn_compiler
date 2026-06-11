# Research: sources/llvm-project/llvm/lib/Target/X86/X86AvoidStoreForwardingBlocks.cpp

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86AvoidStoreForwardingBlocks.cpp`
- Machine SSA X86 pass that rewrites memcpy-like XMM/YMM load+store pairs when a preceding smaller store would trigger Intel store-forwarding block penalties; it finds candidate load/store pairs, scans nearby predecessors for blocking stores, and rebuilds the copy as smaller scalar/XMM chunks.
- Core pieces are `X86AvoidSFBImpl`, `findPotentiallylBlockedCopies`, `findPotentialBlockers`, `breakBlockedCopies`, `buildCopies`, and `buildCopy`; gating comes from `-x86-disable-avoid-SFB`, `-x86-sfb-inspection-limit`, 64-bit mode, simple addressing-mode checks, `MachineMemOperand` alias queries, and SSA `MachineRegisterInfo`.
- Study notes and risks: scope is intentionally narrow (same-MBB memcpy pair, one memoperand, base+disp addresses, first-order predecessors only); the pass mutates instructions but never sets `Changed = true`, so the return value looks wrong; the final `buildCopies` call passes `LMMOffset` for both load/store MMO offsets, unlike earlier calls, which is worth verifying.
