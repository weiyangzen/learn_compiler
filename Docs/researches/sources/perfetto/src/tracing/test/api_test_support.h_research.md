# Research: sources/perfetto/src/tracing/test/api_test_support.h

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/api_test_support.h`
Public-facing test shim intentionally avoiding non-public includes so integration tests can stay honest about API boundaries. It exposes `SystemService`, temp-file helpers, and templated TLS/reset helpers (`DataSourceInternalForTest`, `TracingMuxerImplInternalsForTest`); study this as the contract surface for tests that need internal behavior without pulling internal headers.
