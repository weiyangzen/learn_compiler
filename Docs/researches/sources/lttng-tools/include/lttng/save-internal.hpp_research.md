# Research: sources/lttng-tools/include/lttng/save-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/save-internal.hpp`
Internal packed layout for saved-session attributes. `lttng_save_session_attr` stores fixed-size `session_name` and `configuration_url` buffers plus byte flags for overwrite, omit-name, and omit-output. It mirrors the public save API while making the real ABI explicit to internal code. Risks are the usual fixed-buffer constraints and the need to keep this packed layout aligned with sessiond expectations.
