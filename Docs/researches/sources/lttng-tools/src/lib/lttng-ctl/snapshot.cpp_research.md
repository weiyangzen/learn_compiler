# Research: sources/lttng-tools/src/lib/lttng-ctl/snapshot.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/snapshot.cpp`
- Purpose: snapshot output management and snapshot recording API.
- Key symbols: session commands `lttng_snapshot_add_output/del_output/list_output/record`; iterator-style `lttng_snapshot_output_list_get_next()`; `lttng_snapshot_output_*` allocation/get/set helpers, including URI-validated local/network setters.
- Dependencies/integration: uses `lttng_ctl_ask_sessiond()`, snapshot internal/public structs, and URI parsing to validate destination formats before copying strings into the output object.
- Risks/study notes: `record()` ignores `wait` despite API signature; list iteration returns pointers into internal array owned by the list; network/local URL setters validate shape but mostly store raw strings.
