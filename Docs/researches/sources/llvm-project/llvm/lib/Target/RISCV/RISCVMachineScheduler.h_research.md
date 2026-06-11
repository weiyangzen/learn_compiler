# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineScheduler.h

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVMachineScheduler.h`
- Purpose: declaration of the custom pre-RA RISC-V scheduling strategy class.
- Important symbols: `RISCVPreRAMachineSchedStrategy`, embedded `RISCVVSETVLIInfoAnalysis`, cached `TopInfo`/`BottomInfo`, and overrides for `tryCandidate`, `enterMBB`, `leaveMBB`, `schedNode`.
- Dependencies/config: extends `GenericScheduler` and requires a `MachineSchedContext` carrying the current `MachineFunction` and `LIS`.
- Integration role: header-level interface consumed by scheduler setup code elsewhere to instantiate RISC-V-specific machine scheduling.
- Risks/study notes: the class is lightweight but stateful across MBB entry/exit; correctness of the `.cpp` heuristic depends on the cached `VSETVLIInfo` state staying synchronized with top/bottom scheduling boundaries.
