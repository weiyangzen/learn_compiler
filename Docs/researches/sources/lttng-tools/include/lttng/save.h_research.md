# Research: sources/lttng-tools/include/lttng/save.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/save.h`
Public API for exporting session configurations. It mirrors `load.h`: opaque attribute object, create/destroy, getters/setters for session name, output URL, overwrite, and omission flags, then `lttng_save_session()`. Integration role is persistence of session definitions rather than runtime tracing control. Study note: omission flags mean saved configs can be templated/reused, not just exact snapshots.
