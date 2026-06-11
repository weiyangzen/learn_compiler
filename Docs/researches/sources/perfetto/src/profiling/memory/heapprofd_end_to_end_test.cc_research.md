# Research: sources/perfetto/src/profiling/memory/heapprofd_end_to_end_test.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/heapprofd_end_to_end_test.cc`
- Purpose: large end-to-end test harness covering central/static modes, malloc/custom allocators, startup discovery, multiple heaps/processes, re-init, vfork handling, sampling accuracy, dump-at-max, and trace decoding.
- Important symbols/config: `MakeTraceConfig`, `ContinuousDump`, helper subprocess launchers driven by environment variables, `TraceProcessorTestHelper`, and many validation helpers (`ValidateHasSamples`, `ValidateSampleSizes`, `ValidateRejectedConcurrent`, etc.).
- Dependencies: tracing service test harness, trace processor SQL (`experimental_flamegraph`), public API, heapprofd config protos, subprocess/pipe utilities, GoogleTest parameterization.
- Integration role: this is the highest-level executable spec for how client API, daemon, producer, dumping, and trace consumption fit together.
- Risks: test logic is timing-sensitive (`sleep`, `usleep`, handshakes via env+pipes); behavior differs by platform/build flags, especially startup interception and vfork tests.
- Study notes: the file embeds mini child programs via env-driven branches instead of shipping separate binaries. Accurate tests verify totals like 40 allocated / 25 freed and 30 retained-at-peak, which are strong anchors for understanding bookkeeping semantics.
