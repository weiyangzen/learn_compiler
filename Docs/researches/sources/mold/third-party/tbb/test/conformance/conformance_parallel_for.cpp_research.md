# Research: sources/mold/third-party/tbb/test/conformance/conformance_parallel_for.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_parallel_for.cpp`
Purpose: broad conformance/stress suite for `parallel_for`, covering range-based overloads, integral-step overloads, partitioners, `std::invoke` support, and interaction with custom range/body types. Important symbols are `FooRange`, `FooBody`, `Flog`, `Invoker`/`InvokerStep`, `TestParallelForWithStepSupport`, and `SmartIndex` invoke tests.
Dependencies/integration: relies on `common/test.h`, `common/utils*.h`, `common/test_invoke.h`, `../tbb/test_partitioner.h`, `oneapi/tbb/parallel_for.h`, and partitioner types; it exercises both public API and concept/ABI-sensitive body-copying behavior. Risks/study notes: several tests use global/static state (`Array`, `FooBodyCount`, `pfor_buffer`, static `affinity_partitioner`), so failures may be stateful; `FooBody` destructor scribbles memory to catch lifetime bugs, which is intentionally aggressive and useful for studying copy/destruction guarantees.
