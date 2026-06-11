# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-session-id.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-session-id.hpp`
Defines immutable `app_session_identifier`: app-session ID, recording-session ID, app credentials, application ABI, and buffer-allocation policy. Integration role: compact key used for trace-class lookup and objd-registry storage. Study note: comments emphasize these fields never change, which is why notification code can read copies without session locking.
