# Research: sources/perfetto/src/trace_processor/plugins/experimental_flamegraph/experimental_flamegraph.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_flamegraph/experimental_flamegraph.cc`
Implements `experimental_flamegraph(profile_type, ts, ts_constraints, upid, upid_group, focus_str)` as a static table function dispatching to heap graph, heap profile, or perf flamegraph builders, then optionally filtering/focusing rows. Important logic includes argument validation, `ExtractProfileType`, focus propagation/cumulative recomputation, and `Matcher`; visible risk is a likely bug in `ParseTimeConstraint` where the last branch repeats `">="` but returns `Lt`, suggesting `"<"` was intended.
