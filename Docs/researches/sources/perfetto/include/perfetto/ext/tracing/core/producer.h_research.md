# Research: sources/perfetto/include/perfetto/ext/tracing/core/producer.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/producer.h`
Abstract producer-side lifecycle API. Important callbacks are connection/setup, `SetupDataSource`/`StartDataSource`/`StopDataSource`, `Flush`, and `ClearIncrementalState`, with comments documenting required ordering and service expectations. Integration role is transport-neutral producer contract; risk is concurrency/state management being delegated entirely to implementations.
