# Research: sources/lttng-tools/src/bin/lttng/commands/list-human.cpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/list-human.cpp`
Purpose: new human-readable backend for `lttng list`, building an in-memory presentation tree and rendering styled, optionally truncated terminal output for sessions, domains, channels, event rules, instrumentation points, trackers, and memory usage.

Important symbols/configuration:
- `term_columns()` caches terminal width via `ioctl(TIOCGWINSZ)`; fallback is effectively “no wrapping”.
- Presentation model: abstract `node`, plus `property_set_node`, `block_node`, `group_node`.
- Value formatting hierarchy: `property_value` and concrete `raw/string/literal_string/size/period/count` implementations.
- `renderer` handles indentation, bullets, ANSI-aware truncation, UTF-8 width approximation, compact vs breathe style, and tag rendering.
- Data builders map wrapper objects to nodes: `node_from_session`, `node_from_domain`, `node_from_event_record_channel`, `node_from_event_rule`, PID-grouped instrumentation helpers, process filter helpers, memory-usage helpers.
- `list_human(const list_cmd_config&)` is the entry point and switches between “list sessions” and “list available instrumentation points” modes.

Dependencies:
- Heavy use of `lttng::cli` wrapper types from `list-wrappers.hpp`.
- Formatting/styling helpers from `common/format.hpp`, `common/mint.hpp`, `common/utils.hpp`, `common/mi-lttng.hpp`, `common/time.hpp`.
- LTTng enums/API headers such as `lttng/channel.h`, `lttng/domain.h`, `lttng/stream-info.h`.

Integration role:
- Consumes parsed `list_cmd_config` from `list.cpp`.
- Replaces legacy text formatting with a structured renderer while preserving CLI feature coverage: fields, filters, exclusions, tracker policies, session rotation schedules, memory usage, channel statistics, and Java/Python agent domains.

Risks:
- `_truncate_line()` assumes `line[byte_pos + 1]` is valid when `line[byte_pos] == '\033'`; malformed escape sequences could misbehave.
- UTF-8 width logic counts code points, not display width; wide glyphs/combining marks can misalign or truncate oddly.
- Uses many `std::abort()` branches for unexpected enum values/types, so API evolution can hard-fail the CLI.
- `process_filter_node_from_domain()` treats empty include sets as “allow none”; correct if API semantics match, but worth confirming.
- Memory-usage bar layout depends on hard-coded widths (`72`, `25`, indentation constants), so future format changes can break alignment.

Study notes:
- The file is best read as two layers: a generic render tree and LTTng-specific tree builders.
- The wrappers provide stable, exception-based snapshots; this file mostly translates those snapshots into readable text.
- Agent domains differ from kernel/UST domains: Java/Python event rules are domain-level, not channel-level.
