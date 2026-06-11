# Research: sources/lttng-tools/include/lttng/load-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/load-internal.hpp`
Internal packed ABI for session-load attributes, exposing the real layout behind the public opaque `lttng_load_session_attr`. Key fields are fixed buffers for `session_name` and `input_url`, overwrite flag, raw override URL strings, and `config_load_session_override_attr *override_attr`. Dependencies on `session-config.hpp`, `LTTNG_NAME_MAX`, `PATH_MAX`, and packing macros mean this struct is serialized/shared across internal boundaries. Risks are fixed-size buffer limits and ownership complexity of the raw override pointers versus the public opaque API.
