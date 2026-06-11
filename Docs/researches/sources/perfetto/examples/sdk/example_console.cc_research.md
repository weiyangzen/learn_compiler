# Research: sources/perfetto/examples/sdk/example_console.cc

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/sdk/example_console.cc`
Shows use of the console interceptor instead of persisted trace output: it enables `track_event`, sets `interceptor_config.name = "console"`, then emits a few rendering slices. Dependencies are the same category macros and in-process backend, plus `perfetto::ConsoleInterceptor::Register()`. Study note: this is integration coverage for interceptor plumbing rather than trace collection, so it stops after `StopBlocking()` and does not read back data.
