# Research: sources/lttng-tools/src/bin/lttng-sessiond/hotplug-handler.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/hotplug-handler.hpp`
- Purpose: defines the command protocol used by the hotplug handler thread.
- Important symbols: `command_type` with `ADD_STREAM_GROUP`, `REMOVE_STREAM_GROUP`, `QUIT`; `session_id_t` aliased to `uint64_t`; movable `command` deriving from `lttng::command_base`, carrying `stream_group*` and session id.
- Dependencies/configuration: includes `common/command-queue.hpp`; forward-declares `modules::stream_group`.
- Integration role: shared type boundary between producers of hotplug work and `hotplug-handler.cpp`.
- Risks/study notes: command stores raw pointers, so producers must ensure referenced `stream_group` objects remain valid until processed or removed.
