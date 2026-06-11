# Research: sources/mold/third-party/tbb/test/conformance/conformance_enumerable_thread_specific.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_enumerable_thread_specific.cpp`
- Purpose: large conformance/stress suite for `enumerable_thread_specific` and `flattened2d`, spanning scalar/vector locals, copy/move/assignment, iterator semantics, alignment, allocator variants, combine/combine_each, exception safety during construction, and cross-key-policy conversions.
- Important symbols/config: global knobs `MinThread`, `MaxThread`, `REPETITIONS`, `N`, `RANGE_MIN`, `EXPECTED_SUM`; custom payloads include `minimalNComparable`, `ThrowingConstructor`, `FunctorFinit`, `Accumulator`, and `ClearingAccumulator`; alignment checks use internal masks from `oneapi::tbb::detail`.
- Dependencies/integration: integrates TBB parallel algorithms (`parallel_for`, `parallel_reduce`, `parallel_invoke`), allocators, internal `_utils.h`, and many common test helpers; this is a top-level validation of ETS storage, iteration, flattening, and allocator/padding behavior across thread-key modes.
- Risks/study notes: some checks explicitly depend on TBB internals like cache-line sizing and allocator behavior; exception tests may loop until a non-throwing run succeeds; copy/move semantics are exercised both within and across `ets_no_key`/`ets_key_per_instance`, which is likely where subtle regressions appear.
