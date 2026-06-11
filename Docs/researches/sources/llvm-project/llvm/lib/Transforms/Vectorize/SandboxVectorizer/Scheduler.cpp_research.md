# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Scheduler.cpp

Source group: `group-006699-2d1d9ebd02ee`
Grouped report: `Docs/researches/groups/group-006699-2d1d9ebd02ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Scheduler.cpp`
- Purpose: schedules instruction bundles subject to dependency-graph constraints so scalar instructions can be clustered for vectorization.
- Important symbols: `SchedBundle::cluster`, `getTop`, `getBot`; `Scheduler::trySchedule`, `tryScheduleUntil`, `trimSchedule`, `scheduleAndUpdateReadyList`; `notifyCreateInstr` keeps scheduling state coherent when IR changes; `getBndlSchedState` distinguishes unscheduled, temporary singleton-scheduled, fully scheduled, and conflicting states.
- Dependencies/configuration: tightly coupled to `DependencyGraph`, `DGNode` schedule state, `ReadyList`, and instruction order within a single basic block.
- Integration role: legality and seed passes use it to prove that candidate instructions can be rearranged into a contiguous bundle without violating modeled deps.
- Risks/study notes: current implementation is same-BB only; control-dep handling relies on ready-list ordering outside the DAG; temporary singleton bundles are torn down and recomputed when later scheduling requests overlap.
