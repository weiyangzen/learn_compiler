# Research: sources/mold/third-party/tbb/examples/graph/som/som.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/graph/som/som.hpp`
Purpose: shared SOM data model and global parameter declarations for both sequential and graph-based implementations. Important symbols/config: `_MAIN_C_`/`DEFINE` macro scheme for global definitions; tunables `nElements`, `max_learning_rate`, `radius_decay_rate`, `xMax`, `yMax`, `nPasses`, `cancel_test`; `SOM_element`, `SOMap`, `search_result_type`, and `subsquare_type`. Dependencies/integration: uses `blocked_range2d`, STL containers/tuples, and exposes extern helpers implemented in `som.cpp`. Risks/study notes: heavy use of mutable globals makes behavior compile-unit sensitive; `operator[]` uses `vector::at`, so bounds violations throw; comments mention “single definitions of static variables” but this is done with macros, not actual `static`.
