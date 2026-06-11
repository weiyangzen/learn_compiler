# Research: sources/perfetto/include/perfetto/ext/tracing/ipc/consumer_ipc_client.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/ipc/consumer_ipc_client.h`
Static connector for consumers over a Unix-domain-socket-style service endpoint. It returns a `TracingService::ConsumerEndpoint` and scopes callback lifetime to that endpoint object. Risk/study point: connection callbacks are asynchronous and failure is reported via `OnDisconnect`, not a status return.
