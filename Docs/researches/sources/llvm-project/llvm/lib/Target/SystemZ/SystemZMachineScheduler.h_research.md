# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineScheduler.h

Source group: `group-006594-f50b421fe310`
Grouped report: `Docs/researches/groups/group-006594-f50b421fe310_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZMachineScheduler.h`
Purpose: Declarations for the SystemZ pre-RA and post-RA scheduling strategies.

Important symbols/configuration:
- `SystemZPreRASchedStrategy`
  - State: `Cmp0SrcReg`, `HasDataSequences`.
  - Overrides: `tryCandidate`, `initPolicy`, `initialize`, `schedNode`.
- `SystemZPostRASchedStrategy`
  - Holds `MachineLoopInfo`, `SystemZInstrInfo`, a `TargetSchedModel`, current `MBB`, current `HazardRec`, and persistent `SchedStates`.
  - Nested `Candidate` stores `GroupingCost` and `ResourcesCost`.
  - Nested `SUSorter` orders `Available` first by `isScheduleHigh`, then height, then original order.
  - `SUSet` wraps `std::set<SUnit*>`.
  - Overrides region/mode hooks such as `shouldTrackPressure=false`, `doMBBSchedRegionsTopDown=true`, `enterMBB`, `leaveMBB`, `pickNode`, `schedNode`, `releaseTopNode`.

Dependencies/integration role:
- Includes `SystemZHazardRecognizer.h` and generic machine scheduler headers.
- Encodes the contract between generic LLVM scheduling infrastructure and SystemZ-specific heuristics.

Risks:
- `std::map`/`std::set`-based structures are fine for small scheduling regions but are heuristic infrastructure, not obviously cheap under extreme code size.
- Comments indicate design assumptions, e.g. top-down post-RA scheduling only; extending to bottom-up would require more than local edits.

Study notes:
- The header clearly separates policy intent: pre-RA focuses on latency/coalescing/compare elimination, post-RA on grouping/resources/hazard state continuity.
