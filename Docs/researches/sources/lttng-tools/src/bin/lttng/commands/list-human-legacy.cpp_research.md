# Research: sources/lttng-tools/src/bin/lttng/commands/list-human-legacy.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/list-human-legacy.cpp`
- Purpose: legacy human-readable renderer for `lttng list`, covering available sessions, domains, channels, events, trackers, fields, and rotation schedules.
- Important symbols/configuration: module-global `the_config`; many formatting helpers (`enabled_string`, `logleveltype_string`, `bitness_event`); high-level entry `list_human_legacy(const list_cmd_config&)`.
- Dependencies: rich C++ wrapper model from `list-wrappers.hpp`/`lttng::cli::*`, MI loglevel-name helpers, realpath, tracker wrappers, rotation schedule wrappers, and common domain predicates from `list-common.hpp`.
- Integration role: formatting layer only. It consumes typed wrapper objects and emits textual summaries for both “global inventory” and “single session deep view” modes.
- Risks: global `the_config` makes helper functions context-dependent; many `switch` statements abort/throw on unexpected enum values, so ABI expansion needs synchronized updates; output logic is sprawling and presentation-coupled, making behavior changes easy to miss in review.
- Study notes: strong source for understanding the wrapper types exposed by the list subsystem. It also shows where kernel/UST/agent output semantics diverge: agent domains have no channels, UST tracepoints may have exclusions/loglevels, snapshot sessions suppress some channel statistics.
