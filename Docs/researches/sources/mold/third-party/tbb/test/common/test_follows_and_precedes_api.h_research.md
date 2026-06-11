# Research: sources/mold/third-party/tbb/test/common/test_follows_and_precedes_api.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/test_follows_and_precedes_api.h`
Preview-feature helper for flow-graph `follows(...)` and `precedes(...)` APIs. It classifies node kinds via `testing_method_follows/precedes`, then uses `edge_checker_*` specializations to validate predecessor/successor edge creation semantics across standard nodes, multifunction nodes, overwrite/write-once nodes, and join nodes. It is guarded by `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET`; risk is tight coupling to exact per-node forwarding policy and preview API availability.
