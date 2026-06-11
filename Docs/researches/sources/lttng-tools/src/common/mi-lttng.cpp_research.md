# Research: sources/lttng-tools/src/common/mi-lttng.cpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/mi-lttng.cpp`
- Purpose: central implementation of LTTng machine-interface XML emission, defining schema/version constants, string mappings for many enums, and writer helpers for sessions, domains, channels, events, contexts, trackers, snapshots, rotation, probe locations, and memory-usage reporting.
- Important symbols: global MI string constants, writer lifecycle `mi_lttng_writer_create/destroy`, element helpers `*_open`, `*_close`, primitive element writers, enum-to-string mappers like `mi_lttng_loglevel_string`, `mi_lttng_domaintype_string`, and higher-level serializers such as `mi_lttng_channel_attr`, `mi_lttng_event`, `mi_lttng_rotate`, `mi_lttng_data_stream_info_sets`.
- Dependencies/integration: depends on config-writer/config-session string constants, public LTTng object getters, snapshot/session/channel/event APIs, tracker APIs, and trace archive location getters; this is the main XML-output integration layer used by CLI/reporting commands.
- Risks/study notes: very wide surface area means schema drift and missing enum cases are realistic maintenance risks; many default cases `abort()` because unknown enum values are treated as impossible; the local `xml_element_guard` is a useful pattern to study because it reduces unbalanced XML close errors in newer code paths.
