# Research: sources/lttng-tools/tests/regression/ust/clock-override/lttng-ust-clock-override-test.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/clock-override/lttng-ust-clock-override-test.c`
- Purpose: implements a UST trace clock override plugin used by regression tests.
- Important symbols: `plugin_read64()` freezes time at zero, `plugin_freq()` returns 1 KHz, `plugin_uuid()/name()/description()` provide required clock metadata, and `lttng_ust_clock_plugin_init()` registers all callbacks then enables override.
- Dependencies/integration: depends on `<lttng/ust-clock.h>` callback registration APIs and exports `lttng_ust_clock_plugin_init` for plugin loading.
- Risks/study notes: failures are fatal via `exit(EXIT_FAILURE)`, which is appropriate for a plugin test fixture. The frozen clock makes traces deterministic but unrealistic, so the plugin is strictly for validation scenarios.
