# Research: sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/SchedulerTest.cpp

Source group: `group-007271-5f24d0aaefa7`
Grouped report: `Docs/researches/groups/group-007271-5f24d0aaefa7_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/SchedulerTest.cpp`
- Purpose: unit-tests `sandboxir::Scheduler`, `SchedBundle`, `DependencyGraph`, and `ReadyListContainer` using parsed IR plus LLVM AA/TLI/DT setup from `SchedulerTest::parseIR` and `getAA`; helpers include `getBasicBlockByName`.
- Coverage/integration: exercises bundle clustering/reassignment/erase callbacks, legality of bottom-up and top-down scheduling, trim/reschedule behavior, back-to-back bundle placement, cross-basic-block rejection, DAG notification on inserted instructions, ready-list ordering (PHI > non-PHI > terminator, then program order), and internal-state probes via `SchedulerInternalsAttorney`; main risks are tight coupling to scheduler invariants and manual DAG mutation (`DAG.extend`, `Sched.clear`) that can make tests brittle if internals change.
