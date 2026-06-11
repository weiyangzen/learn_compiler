# Research: sources/lttng-tools/src/lib/lttng-ctl/save.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/save.cpp`
- Purpose: public API for “save session configuration” attributes and command submission.
- Key symbols: `lttng_save_session_attr_*` getters/setters and `lttng_save_session()` which copies the full attr struct into `lsm.u.save_session.attr`.
- Dependencies/integration: uses raw `LTTCOMM_SESSIOND_COMMAND_SAVE_SESSION` RPC and `uri_parse_str_urls()` validation for local-path output URLs.
- Risks/study notes: unlike load, save does not normalize to parsed override structs; it copies the struct by value into the command, so ABI/layout changes to `lttng_save_session_attr` are wire-sensitive.
