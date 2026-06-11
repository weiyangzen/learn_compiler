# Research: sources/mold/third-party/tbb/include/oneapi/tbb/partitioner.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/partitioner.h`
Defines partitioner policies shared by `parallel_for`, `parallel_reduce`, `parallel_scan`, etc. Key pieces are `tree_node`/`wait_node`, `fold_tree`, `range_vector`, base CRTP partition machinery (`partition_type_base`, `adaptive_mode`, `proportional_mode`, `linear_affinity_mode`, `dynamic_grainsize_mode`), concrete partition types, and public partitioner classes (`simple_partitioner`, `auto_partitioner`, `static_partitioner`, `affinity_partitioner`). Depends on task internals, small-object allocation, task arenas, cache-aligned allocation, and range concepts. Integration role: encapsulates range splitting, affinity, steal feedback, and demand-based rebalancing. Risks/study notes: many algorithms rely on subtle `my_divisor`/`my_max_depth` invariants; affinity storage is arena-size sensitive; `fold_tree` is core join/lifetime logic for reduce-family algorithms.
