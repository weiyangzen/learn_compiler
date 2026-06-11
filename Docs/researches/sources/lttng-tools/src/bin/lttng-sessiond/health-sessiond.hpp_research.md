# Research: sources/lttng-tools/src/bin/lttng-sessiond/health-sessiond.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/health-sessiond.hpp`
- Purpose: declares health-monitoring categories for sessiond threads and the health thread launcher.
- Important symbols: `enum health_type_sessiond` assigns stable numeric slots such as `CMD`, `APP_MANAGE`, `KERNEL`, `CONSUMER`, `NOTIFICATION`, `ROTATION`, and `ACTION_EXECUTOR`; `NR_HEALTH_SESSIOND_TYPES` sizes the health app.
- Dependencies/configuration: depends on `lttng/health-internal.hpp`; exports `the_health_sessiond`.
- Integration role: shared enum namespace for thread registration and health bit reporting in `health.cpp`, `manage-apps.cpp`, `manage-consumer.cpp`, and `hotplug-handler.cpp`.
- Risks/study notes: numeric values are part of the externally reported bit layout; gaps in enum numbering (`5` absent) mean callers must use `NR_HEALTH_SESSIOND_TYPES` rather than assumptions about continuity.
