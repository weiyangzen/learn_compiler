# Research: sources/perfetto/include/perfetto/ext/tracing/core/null_consumer_endpoint_for_testing.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/null_consumer_endpoint_for_testing.h`
No-op `ConsumerEndpoint` implementation for tests and downstream compatibility. It absorbs interface churn by providing empty overrides for all endpoint methods. Risk/study note: this is intentionally not behaviorally correct, so it should only satisfy compile-time/interface needs.
