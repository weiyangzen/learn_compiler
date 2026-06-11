# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCEarlyReturn.cpp

Source group: `group-006547-3704a54b826d`
Grouped report: `Docs/researches/groups/group-006547-3704a54b826d_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCEarlyReturn.cpp`
- Purpose: post-RA `MachineFunctionPass` that rewrites trivial return blocks into earlier `blr`/conditional return forms, reducing branch-to-return sequences that if-conversion missed.
- Important symbols:
  - `PPCEarlyReturn::processBlock(MachineBasicBlock&)`: core transform; only touches blocks whose effective body is a single `BLR`/`BLR8`.
  - Rewrites:
    - `PPC::B` to cloned `BLR`/`BLR8`
    - `PPC::BCC` to `PPC::BCCLR`
    - `PPC::BC` / `PPC::BCn` to `PPC::BCLR` / `PPC::BCLRn`
  - Stats: `NumBLR`, `NumBCLR`.
  - Requires `MachineFunctionProperties().setNoVRegs()`: intended after virtual register elimination.
- Dependencies/configuration:
  - Uses `PPCInstrInfo` for opcode descriptors, `CloneMachineInstr`, CFG utilities like `removeSuccessor`, and block iterators skipping PHIs/debug.
- Integration role:
  - Canonical late CFG cleanup for PowerPC return paths; it can also fold a now-single-predecessor return block into its layout predecessor and erase empty return blocks.
- Risks:
  - Very conservative eligibility: any extra non-debug/non-terminator content in the return block blocks optimization.
  - CFG/reference tracking is branch-operand based plus `hasAddressTaken`; correctness depends on all relevant branch forms being recognized.
- Study notes:
  - Read `processBlock` as two phases: predecessor rewriting, then return-block cleanup.
  - The pass mutates both instructions and CFG edges, so `make_early_inc_range(MF)` is important to safely erase blocks while iterating.
