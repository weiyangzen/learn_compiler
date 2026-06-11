# Research: sources/perfetto/include/perfetto/ext/ipc/client_info.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/ipc/client_info.h`
Purpose: immutable identity record for remote IPC clients. Important symbols: `ClientInfo` fields/accessors for `client_id`, `uid`, `pid`, `machine_id`, and `machine_name`, plus comparison operators. Integration role: passed into services to identify the currently serviced remote endpoint. Risks/study: comments indicate some fields mirror trace packet identity fields and must stay in sync with other schema consumers.
