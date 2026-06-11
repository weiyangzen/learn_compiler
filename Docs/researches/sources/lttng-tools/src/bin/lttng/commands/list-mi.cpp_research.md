# Research: sources/lttng-tools/src/bin/lttng/commands/list-mi.cpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/list-mi.cpp`
Purpose: machine-interface/XML backend for `lttng list`, serializing sessions, domains, channels, events, trackers, and memory-usage data using MI writer helpers.

Important symbols/configuration:
- File-global state: `the_writer` and `the_config`.
- XML emit helpers: `mi_write_event`, `mi_write_domain`, `mi_lttng_pseudo_domain`.
- Listing flows split by target: instrumentation points, UST fields, kernel tracepoints/syscalls, channels, sessions, domains.
- Tracker serialization via `write_tracker`, `write_domain_trackers`, and `write_process_attr_values`.
- Session-specific flows: `handle_no_session_name()`, `handle_with_session_name()`, `list_all_session_domains()`, `write_session_rotation_schedules()`.
- Entry point: `list_mi(const list_cmd_config&)`.

Dependencies:
- Same `lttng::cli` snapshot wrappers as the human backend.
- MI writer APIs in `common/mi-lttng.hpp`.
- Raw LTTng types/functions for XML conversion helpers.

Integration role:
- Selected by `cmd_list()` when `lttng_opt_mi` is enabled.
- Mirrors most logical branches of `list-human.cpp`, but emits XML instead of formatted text.

Risks:
- Relies on global mutable state; not reentrant or thread-safe.
- Correctness depends on every open XML element being matched with the right close count; early-return paths are exception-based, so structure is fragile.
- Some behaviors intentionally differ from human mode, e.g. domain/channel/session nesting rules and “pseudo-domain” use for instrumentation-point listing.

Study notes:
- The file is organized around XML nesting discipline.
- Wrapper sets are already sorted/snapshotted, so the MI code is mostly serialization and filtering.
