# Research: sources/perfetto/src/tracing/test/api_test_support.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/api_test_support.cc`
Test-only bridge from public API tests into internal tracing machinery. Key symbols are `SystemService` lifecycle helpers, muxer test knobs (`SyncProducers`, `SetBatchCommitsDuration`, `DisableReconnectLimit`, `EnableDirectSMBPatching`), temp-file creation, and `TracingMuxerImplInternalsForTest`; dependencies are `TracingMuxerImpl`, buildflags, and `TestHelper` under IPC. Main risks are heavy `reinterpret_cast` access to singleton internals, global `g_system_service` state, and platform-specific temp-file behavior.
