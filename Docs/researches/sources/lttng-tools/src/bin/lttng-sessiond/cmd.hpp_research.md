# Research: sources/lttng-tools/src/bin/lttng-sessiond/cmd.hpp

Source group: `group-007317-f71ce9b8f87d`
Grouped report: `Docs/researches/groups/group-007317-f71ce9b8f87d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/cmd.hpp`
Purpose: declaration surface for the command subsystem used by the session daemon’s dispatch layer.

Important symbols/configuration: `cmd_completion_handler` defines post-command deferred work; comments make clear handlers run without locks and can override normal reply timing. The header exposes the full `cmd_*` API grouped by concern: sessions, channels, events, listing, snapshotting, rotation, triggers, metadata, and reclaim.

Dependencies: depends on `command_ctx`, session types, snapshot output types, tracker/public ctl memory helpers, trace chunk types, and public kernel/trigger/error-query types.

Integration role: this is the contract between request dispatch code and the concrete implementations in `cmd.cpp`. It also documents which operations return `int`, `enum lttng_error_code`, object pointers, or RAII wrapper types like `lttng::ctl::trigger`.

Risks: API surface mixes exception-throwing implementations with C-style return conventions, and several functions transfer ownership through raw pointers (`return_descriptor`, `return_triggers`, `_results`, output arrays). Callers need to respect differing success/failure conventions carefully.

Study notes: use this as the index for navigating `cmd.cpp`; the grouping here mirrors the subsystem boundaries fairly well.
