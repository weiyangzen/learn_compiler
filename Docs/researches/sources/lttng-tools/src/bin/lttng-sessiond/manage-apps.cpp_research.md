# Research: sources/lttng-tools/src/bin/lttng-sessiond/manage-apps.cpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/manage-apps.cpp`
- Purpose: implements the thread that watches registered UST application command sockets for hangups/errors and processes deferred app unregistration commands.
- Important symbols: `thread_application_management()` polls the apps command pipe, quit pipe, and `unregistration_queue.wake_fd()`. New app sockets read from `apps_cmd_pipe` are added to the poll set; socket hangup/error triggers `ust_app_unregister_by_socket()`. Deferred `UNREGISTER_AND_DESTROY_APP` commands call `ust_app_unregister_and_destroy()`.
- Dependencies/configuration: uses `lttng_poll_*`, health registration as `HEALTH_SESSIOND_TYPE_APP_MANAGE`, testpoints, UST app helpers, and a `command_queue` from `manage-apps.hpp`.
- Integration role: launched from `main.cpp`; it is the cleanup side of app lifecycle management and the deadlock-avoidance target for deferred unregistration.
- Risks/study notes: it intentionally never writes commands to apps; it only detects remote closure/error. Poll-set growth is dynamic per app socket, so leaks or missed removals would accumulate descriptors.
