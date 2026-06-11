# Research: sources/mold/third-party/tbb/test/tbb/test_profiling.cpp

Source group: `group-007421-43c059b4f124`
Grouped report: `Docs/researches/groups/group-007421-43c059b4f124_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_profiling.cpp`
- Purpose: compile/run-sanity coverage for TBB profiling hooks, mostly `tbb::profiling::set_name` across mutexes, flow graph objects, and profiling events.
- Important symbols:
  - `TEST_CASE_TEMPLATE("Mutexes set_name", ...)`: exercises `set_name` on several mutex classes, including speculative variants.
  - Windows-only wide-string overload test for `set_name`.
  - Many one-off `TEST_CASE`s instantiate a flow-graph node type and call `tbb::profiling::set_name(node, "...")`.
  - `tbb::profiling::event` test calls both instance `emit()` and static `emit("...")`.
- Dependencies/configuration:
  - Uses `common/test.h` doctest harness.
  - Pulls in many TBB headers: synchronization primitives, flow graph, and `tbb/profiling.h`.
  - Windows conditional for wchar overload coverage.
- Integration role: interface coverage only; it confirms symbol availability and basic callability rather than observable profiling backend behavior.
- Risks:
  - No assertions on profiling side effects, emitted metadata, or backend integration.
  - Some tested types (`speculative_spin_mutex`, etc.) depend on platform/build support and may exist mainly for compile coverage.
- Study notes:
  - The file is valuable for API surface inventory: it enumerates most flow-graph node types that expose profiling naming.
  - `Body`, `async_body`, `mf_body`, and `seq_inspector` are just minimal constructors/helpers to satisfy node template requirements.
