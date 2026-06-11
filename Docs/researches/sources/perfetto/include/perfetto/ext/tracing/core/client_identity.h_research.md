# Research: sources/perfetto/include/perfetto/ext/tracing/core/client_identity.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/client_identity.h`
Small value object grouping `uid`, `pid`, and `machine_id` for connected clients. Integration role is metadata propagation through tracing core into trace packets and access control decisions. Risk/study note: “presence” is inferred from invalid sentinel values in `base::sys_types`, not optional fields.
