# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCBranchCoalescing.cpp

Source group: `group-006546-975df2f114e5`
Grouped report: `Docs/researches/groups/group-006546-975df2f114e5_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCBranchCoalescing.cpp`
- Purpose: `MachineFunctionPass` that collapses repeated triangle-shaped branches guarded by the same condition into one branch region to improve scheduling and remove empty glue blocks.
- Important symbols/configuration: `CoalescingCandidateInfo` captures `BranchBlock`, `BranchTargetBlock`, `FallThroughBlock`, branch condition operands, and movement constraints (`MustMoveDown`/`MustMoveUp`). `canCoalesceBranch` requires `analyzeBranch` success, exactly two successors, empty fallthrough, no EH pad, and no implicit branch operands. `identicalOperands` uses `MachineOperand::isIdenticalTo` plus `TII->produceSameValue` for virtual-register equivalence.
- Integration role: `canMerge` determines whether instructions from the middle block can legally move upward or downward around PHIs; `mergeCandidates` splices instructions, transfers successors, updates PHIs, and erases the now-empty blocks.
- Dependencies: depends on `MachineDominatorTree`, `MachinePostDominatorTree`, `MachineRegisterInfo`, and `TargetInstrInfo`.
- Risks: intentionally PPC-oriented despite generic-looking structure. It refuses implicit-operands branches, only handles the documented triangle pattern, and PHI safety is subtle. Several structural assumptions are enforced with `llvm_unreachable`.
- Study notes: the long header example matches the actual algorithm closely; follow that example while reading `canCoalesceBranch`, `canMerge`, then `mergeCandidates`.
