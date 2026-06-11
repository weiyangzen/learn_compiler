# Research: sources/lttng-tools/include/lttng/rotation.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/rotation.h`
Public API for immediate session rotation, querying rotation state/archive location, and managing periodic/size-based rotation schedules. Key pieces are rotation state/status enums, schedule types, opaque handle/schedule/set types, and helpers to create/set/get/destroy schedules and add/remove/list them per session. It integrates closely with `location.h` because completed rotations expose archive locations through that API. Notable risk: `LTTNG_ROTATION_STATUS_SCHEDULE_ALREADY_SET` and `..._NOT_SET` are both `-3`, so callers must interpret by context rather than unique numeric value.
