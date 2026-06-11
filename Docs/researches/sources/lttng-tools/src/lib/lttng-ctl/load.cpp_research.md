# Research: sources/lttng-tools/src/lib/lttng-ctl/load.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/load.cpp`
- Purpose: public API for configuring and executing “load session” operations from saved configuration.
- Key symbols: `lttng_load_session_attr_*` create/destroy/get/set accessors; `reset_load_session_attr_urls()` centralizes override cleanup; `validate_attr()` rejects ambiguous “override session name while loading multiple sessions”; `lttng_load_session()` delegates to `config_load_session()`.
- Dependencies/integration: uses URI parsing/formatting helpers, `config_load_session_override_attr`, default control/data ports, and session config subsystem rather than raw sessiond RPC.
- Risks/study notes: override URL setters allocate/canonicalize strings in multiple forms (`raw_*` vs parsed values); `set_override_session_name()` leaks prior `session_name` if called repeatedly because it overwrites without freeing existing content.
