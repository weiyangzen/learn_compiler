# Research: sources/perfetto/include/perfetto/ext/tracing/ipc/producer_ipc_client.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/ipc/producer_ipc_client.h`
Producer-side IPC connector with overloads for socket name or adopted connected socket, plus optional producer-provided shared memory and unbound arbiter. Important config is `ConnectionFlags`, SMB scraping mode, size/page hints, and adoption behavior. Main risk is startup/adoption failure handling: comments say endpoint disconnects while SMB/arbiter remain valid, so callers need careful lifetime and retry logic.
