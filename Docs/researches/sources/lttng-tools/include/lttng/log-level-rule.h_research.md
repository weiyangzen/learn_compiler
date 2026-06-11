# Research: sources/lttng-tools/include/lttng/log-level-rule.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/log-level-rule.h`
Public opaque C API for log-level rule construction and inspection. Important symbols are the type/status enums, two constructors (`exactly`, `at_least_as_severe_as`), typed getters, and destroy function; all are exported and type-checked through documented preconditions. It integrates into event-rule filtering for logging domains. Risk is that numeric level interpretation depends on the selected logging backend, so the header intentionally points users to multiple loglevel enum families.
