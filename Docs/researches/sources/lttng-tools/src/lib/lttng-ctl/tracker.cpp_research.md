# Research: sources/lttng-tools/src/lib/lttng-ctl/tracker.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/tracker.cpp`
- Purpose: process-attribute tracker client API for inclusion sets and tracking policies across kernel/UST domains.
- Key symbols: `lttng_process_attr_tracker_handle` caches session/domain/attr and optional inclusion set; `lttng_session_get_tracker_handle()` validates tracker existence via a policy query; macro-generated add/remove functions cover pid/vpid/uid/vuid/gid/vgid and string/integral forms; `lttng_process_attr_tracker_handle_get_inclusion_set()` deserializes returned value sets; compatibility wrappers `lttng_track_pid/untrack_pid/list_tracker_pids` map old PID-tracker API to the generic tracker machinery.
- Dependencies/integration: depends on sessiond tracker commands, `common/tracker.hpp` serialization/deserialization, and `lttng_process_attr_values` helper APIs.
- Risks/study notes: macro expansion hides many protocol variants but all use the same wire command families; old PID wrappers translate domain to process vs virtual-process IDs, so behavior differs between kernel and UST.
