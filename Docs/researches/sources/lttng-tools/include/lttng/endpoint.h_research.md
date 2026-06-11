# Research: sources/lttng-tools/include/lttng/endpoint.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/endpoint.h`
Purpose: public opaque endpoint declarations and exported singleton endpoints. Important symbols: opaque `struct lttng_endpoint`, `lttng_session_daemon_notification_endpoint`, `lttng_session_daemon_command_endpoint`. Dependencies: export machinery only. Integration role: endpoints abstract the target for notification channels and error queries without exposing transport details. Risks/study notes: globals imply singleton/shared endpoint objects; callers should treat them as borrowed immutable handles.
