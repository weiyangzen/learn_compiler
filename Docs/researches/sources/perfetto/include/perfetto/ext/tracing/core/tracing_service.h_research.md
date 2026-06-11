# Research: sources/perfetto/include/perfetto/ext/tracing/core/tracing_service.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/tracing_service.h`
Main transport-neutral tracing service API. It defines `ProducerEndpoint`, `ConsumerEndpoint`, `RelayEndpoint`, init options, and `TracingService` creation/connection methods, with extensive comments on threading, shared-memory ownership, startup tracing, scraping, cloning, bugreport save, and relay clock sync. This is the central integration contract of the tracing stack; risks are broad lifecycle complexity and many optional/legacy paths that downstream transports must honor exactly.
