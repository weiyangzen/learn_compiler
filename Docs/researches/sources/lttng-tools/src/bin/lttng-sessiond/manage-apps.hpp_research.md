# Research: sources/lttng-tools/src/bin/lttng-sessiond/manage-apps.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/manage-apps.hpp`
- Purpose: defines the deferred application-management command type and exposes the thread launcher.
- Important symbols: `app_management::command_type::UNREGISTER_AND_DESTROY_APP`; movable `command` holding `ust::app*`; `launch_application_management_thread(...)`.
- Dependencies/configuration: includes `lttng-sessiond.hpp` and `common/command-queue.hpp`.
- Integration role: command boundary for deferring UST app teardown out of URCU release/notification contexts.
- Risks/study notes: raw `ust::app*` ownership is external, so queue producers must only enqueue objects whose lifetime is coordinated with this thread.
