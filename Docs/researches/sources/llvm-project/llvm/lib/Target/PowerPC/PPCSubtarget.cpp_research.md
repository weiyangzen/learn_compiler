# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCSubtarget.cpp

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSubtarget.cpp`
- Purpose: implements PPC subtarget construction, feature parsing/validation, scheduling policy, ABI queries, and GlobalISel component wiring.
- Important symbols/config: `initializeSubtargetDependencies`, `initializeEnvironment`, and `initSubtargetFeatures` derive default CPU/TuneCPU, set `InstrItins`, parse features, enforce feature legality, and establish stack alignment/endian/ABI constraints; scheduler hooks always enable machine scheduler and post-RA scheduler, optionally pipeliner via `ppc-enable-pipeliner`.
- Dependencies/integration: owns `PPCSelectionDAGInfo`, `PPCCallLowering`, `PPCLegalizerInfo`, `PPCRegisterBankInfo`, and instruction selector creation; queried heavily by `PPCTargetMachine` and passes for ABI/scheduling decisions.
- Risks/study notes: this is a major policy choke point, especially for AIX TLS attributes, SPE/FPU incompatibility, and code-model behavior; `InstrItins` are set before `ParseSubtargetFeatures`, so both itinerary and sched-model paths matter when tracing schedule selection.
