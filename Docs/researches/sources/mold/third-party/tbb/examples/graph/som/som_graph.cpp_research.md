# Research: sources/mold/third-party/tbb/examples/graph/som/som_graph.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/graph/som/som_graph.cpp`
Purpose: main graph-based SOM example showing speculative BMU search and cancellation across multiple TBB flow graphs. Important symbols/config: `_MAIN_C_` activates global definitions from `som.hpp`; `BMU_search_body`, `search_node`, `build_BMU_graph`, `cancel_submaps`, `restart_submaps`, `graph_BMU`, `graph_teach`; CLI parameters include thread range, `radius_fraction`, epochs, `--cancel-test`, `--debug`, `--nospeculate`. Dependencies/integration: combines `som.hpp` math with oneTBB `flow_graph`, `task_arena`, `global_control`, and common CLI utilities. Risks/study notes: manual allocation/deletion of graphs and nodes is extensive; there are many global mutable arrays (`g`, `q`, `s_array`, `g_array`) and speculative control state, so lifetime bugs would be subtle; cancellation/restart behavior is the main concept to study.
