# Research: sources/mold/third-party/tbb/test/tbb/test_function_node.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_function_node.cpp`
- Purpose: black-box coverage for `tbb::flow::function_node` across bounded concurrency, buffering vs rejecting policy, unlimited mode, body copying/reset, concept constraints, follows/precedes preview API, and `try_put_and_wait`.
- Important symbols/configuration: `buffered_levels`, `concurrency_levels`, `unlimited_concurrency`, `buffered_levels_with_copy`, `test_function_node_with_continue_msg_as_input`, preview-gated `test_try_put_and_wait_*`; constants `N=100`, `MAX_NODES=4`; `inc_functor` validates `copy_body` and `rf_reset_bodies`.
- Dependencies: TBB flow graph, `spin_rw_mutex`, `global_control`, and extensive harness support from `common/graph_utils.h`, `common/test_follows_and_precedes_api.h`, and `common/concepts_common.h`.
- Integration role: validates the core execution contract of one of the most widely used flow-graph nodes, including sender/receiver fan-in/out and scheduler-sensitive saturation behavior.
- Risks: many tests assume exact counts and specific ordering under serial/unlimited modes; preview sections are compile-time feature gated and may drift with upstream semantic changes; some coverage relies on harness internals rather than end-user scenarios.
- Study notes: the file is structured around policy classes; bounded `rejecting` tests emphasize saturation and predecessor pulling, while buffered tests emphasize message retention and body-copy/reset semantics.
