# Research: sources/perfetto/test/end_to_end_benchmark.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/end_to_end_benchmark.cc`
Purpose: Google Benchmark harness for end-to-end producer and consumer throughput/CPU cost. Important symbols: `BenchmarkProducer`, `BenchmarkConsumer`, argument generators for saturated/constant-rate scenarios, and counters like `Ser CPU`, `Ser ns/m`, `Con Speed`. Dependencies: benchmark library, `TestHelper`, fake producer, timing APIs, and deterministic test-event payloads. Integration role: performance regression measurement rather than correctness-only testing. Risks/study notes: functional-only mode is controlled by `BENCHMARK_FUNCTIONAL_TEST_ONLY`; producer/consumer rates are synthesized from test-config knobs.
