# Research: sources/lttng-tools/include/lttng/load.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/load.h`
Public API for loading saved session configurations. Core symbols are the opaque `lttng_load_session_attr`, create/destroy, getters/setters for source URL and output overrides, and `lttng_load_session()`. It integrates session XML/config loading into liblttng-ctl, with comments documenting accepted URL forms and negative `LTTNG_ERR_*` error returns. Study note: the setter/getter split mirrors `save.h`, and override semantics are important because they intentionally supersede configuration-file contents.
