# Research: sources/perfetto/test/client_api_example.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/test/client_api_example.cc`
Public-SDK example program, also used to validate the amalgamated SDK build. It defines `MyDataSource`, demonstrates setup/start/stop hooks, config decoding (`GpuCounterConfig`), async stop handling, trace emission with `TraceContext`, registration via `DataSourceDescriptor`, and periodic packet writing; risks/study notes: it intentionally loops forever, uses only public headers, and is a good reference for consumer-facing tracing API shape rather than internal mechanics.
