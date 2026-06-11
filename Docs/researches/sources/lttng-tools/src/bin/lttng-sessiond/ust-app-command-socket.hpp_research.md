# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-command-socket.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-command-socket.hpp`
Declares `app_command_socket`, nested `protocol_guard`, and `app_communication_error`. Integration role: the typed command surface used throughout UST app/session/channel/event code instead of calling `lttng_ust_ctl_*` directly. Risk/study note: correctness depends on all protocol users going through `lock()` because the underlying protocol is explicitly non-multiplexed.
