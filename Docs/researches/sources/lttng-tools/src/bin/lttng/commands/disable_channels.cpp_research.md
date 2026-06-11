# Research: sources/lttng-tools/src/bin/lttng/commands/disable_channels.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/disable_channels.cpp`
- Purpose: implements `lttng disable-channel` for kernel or userspace domains.
- Important symbols/configuration: `opt_kernel`, `opt_userspace`, `opt_session_name`; `disable_channels()` tokenizes a comma-separated channel list and calls `lttng_disable_channel()` per entry.
- Dependencies: `lttng_create_handle`, `lttng_disable_channel`, domain-type printing from `lttng/domain-internal.hpp`, default-session lookup, and MI channel serialization helpers.
- Integration role: simple front-end that validates exactly one tracing domain, resolves the session, iterates channels, and records per-channel success in MI mode.
- Risks: uses `strtok`, so input buffer is mutated and parsing is not thread-safe; global `handle`/`writer` state; error handling downgrades some failures to warnings, so callers need to inspect return codes carefully.
- Study notes: the command assumes only kernel and UST domains; agent domains are intentionally absent here. MI output emits partial channel state rather than re-querying actual channel configuration.
