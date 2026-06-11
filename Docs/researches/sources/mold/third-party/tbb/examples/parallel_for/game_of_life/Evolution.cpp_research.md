# Research: sources/mold/third-party/tbb/examples/parallel_for/game_of_life/Evolution.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/game_of_life/Evolution.cpp`
Purpose: implements sequential and parallel evolution loops plus the `parallel_for` worker used to update cell states. Important symbols: `Evolution::UpdateMatrix`, `SequentialEvolution::Run/Step`, `ParallelEvolution::Run/Step`, internal `tbb_parallel_task` with static `Matrix*`/`char*` payload, `GRAIN_SIZE` selected by `USE_SSE`. Dependencies/integration: depends on `Evolution.hpp`, `Board.hpp`, `UpdateState`, oneTBB timing and `global_control`. Risks/study notes: `ParallelEvolution::Run` allocates a local `global_control*` and deletes it twice on the early-break path; `tbb_parallel_task` uses static shared pointers, acceptable here only because one parallel step runs at a time; timing math stores `work_time` but uses `t0` inconsistently.
