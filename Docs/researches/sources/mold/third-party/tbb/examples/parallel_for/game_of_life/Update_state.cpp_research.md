# Research: sources/mold/third-party/tbb/examples/parallel_for/game_of_life/Update_state.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/game_of_life/Update_state.cpp`
Purpose: contains both SSE and scalar implementations of Game-of-Life state transition. Important symbols: under `USE_SSE`, bit-packed helpers `create_record`, `sum_offset`, `shift_left2D`, `shift_right2D`, and `UpdateState`; otherwise scalar `GetAdjacentCellState`, `CheckCell`, and linear `UpdateState`. Dependencies/integration: included via `Evolution.hpp`; called by both serial and parallel evolution. Risks/study notes: SSE path is heavily specialized to width assumptions (`301`, stack arrays sized around `300`) and is not obviously general-purpose despite using `m_matrix->width`; scalar path uses toroidal wraparound and inclusive `end`; this file is the hotspot for correctness/performance review.
