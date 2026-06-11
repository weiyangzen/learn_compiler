# Research: sources/mold/third-party/tbb/test/conformance/conformance_combinable.cpp

Source group: `group-007414-72e1ba9548ad`
Grouped report: `Docs/researches/groups/group-007414-72e1ba9548ad_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_combinable.cpp`
- Purpose: broad conformance coverage for `oneapi::tbb::combinable`, spanning scalar/vector accumulation, copy/move operations, initialization functors, `combine`/`combine_each`, `clear`, and thread-local slot allocation behavior.
- Important symbols/config: `minimalCombinable` tracks construction/destruction; `ParallelScalarBody` and `ParallelVectorForBody` drive `parallel_for`; `RunParallelScalarTests`, `RunParallelVectorTests`, and `RunMoveSemanticsForStateTrackableObjectTest` are the core harnesses; thread counts are limited to `1..4`.
- Dependencies: `combinable`, `parallel_for`, `blocked_range`, `global_control`, `tbb_allocator`, plus numerous common helpers such as `StateTrackable`, `SpinBarrier`, and move-support fixtures.
- Integration role: this file validates `combinable` as a thread-local accumulation primitive usable with PODs, user-defined types, and allocator-backed containers, and checks that copy/move semantics preserve or transfer local state as intended.
- Risks/study notes: it mixes API contract checks with lifecycle accounting; the local-allocation test is subtle because `local(bool&)` must report first access correctly per slot; equality on floating-point sums is accepted here because the workload intentionally avoids accumulated rounding drift.
