# Research: sources/mold/third-party/tbb/test/tbb/test_join_node_preview.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_join_node_preview.cpp`
- Purpose: preview-feature testbed for join-node follows/precedes constructors and `try_put_and_wait` behavior across queueing, reserving, standard key matching, and message-based key matching.
- Important symbols/configuration: enables `TBB_PREVIEW_FLOW_GRAPH_FEATURES`; `jn_follows_and_precedes`, `jn_msg_key_matching_follows_and_precedes`, `test_try_put_and_wait_queueing`, `test_try_put_and_wait_reserving`, `test_try_put_and_wait_key_matching`; `int_wrapper` models both explicit-functor and message-key cases.
- Dependencies: `test_join_node.h`, `common/test_join_node_multiple_predecessors.h`, and `common/test_follows_and_precedes_api.h`.
- Integration role: consolidates preview-only API coverage that does not belong in the stable join-node test files.
- Risks: ordering assertions in `try_put_and_wait` are deliberately specific to single-thread (`task_arena(1)`) execution and queue/pull semantics; preview APIs are more likely to shift upstream.
- Study notes: the `try_put_and_wait` cases are useful for understanding how join-node backpressure composes with serial rejecting successors and different input-port storage models.
