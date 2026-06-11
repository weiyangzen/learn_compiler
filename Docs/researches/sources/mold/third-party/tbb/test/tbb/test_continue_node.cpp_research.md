# Research: sources/mold/third-party/tbb/test/tbb/test_continue_node.cpp

Source group: `group-007417-3e712e0dd5ae`
Grouped report: `Docs/researches/groups/group-007417-3e712e0dd5ae_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_continue_node.cpp`
Purpose: validates `tbb::flow::continue_node` semantics under concurrent predecessor signaling, copy/reset of bodies, cross-graph predecessor wiring, lightweight policy, follows/precedes preview APIs, successor-cache specialization, C++20 constraints, and `try_put_and_wait` preview behavior. Important symbols: `fake_continue_sender`, `parallel_puts`, `run_continue_nodes`, `inc_functor`, `test_two_graphs`, `lightweight_policy_body`, `test_successor_cache_specialization`, and the three `test_try_put_and_wait*` helpers. Dependencies: `tbb/flow_graph.h`, graph harness utilities, preview macros `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET` and `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT`, plus concept helpers. Integration role: combines black-box flow-graph execution checks with a few semi-internal hooks like `tbb::detail::d2::register_predecessor` to verify threshold accounting and scheduling behavior. Risks/study notes: some tests intentionally rely on unsupported or backward-compatibility scenarios such as connecting nodes across different graphs; preview-gated tests document evolving API behavior.
