# Research: sources/lttng-tools/tests/utils/bt2_plugins/lttngtest-plugin.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/utils/bt2_plugins/lttngtest-plugin.cpp`
- Purpose: registers the `lttngtest` BT2 plugin module and its filter/sink component classes.
- Important symbols: `BT_PLUGIN(...)`, `BT_PLUGIN_FILTER_COMPONENT_CLASS(event_name, ...)`, `BT_PLUGIN_SINK_COMPONENT_CLASS(field_stats, ...)`, supported MIP version hooks.
- Dependencies: BT2 plugin macros and the two component headers.
- Integration role: module entry point making the test filter/sink loadable by Babeltrace 2 graphs.
- Risks/study notes: supported MIP range is hard-coded to `[0,1]`; plugin compatibility changes require touching this file.
