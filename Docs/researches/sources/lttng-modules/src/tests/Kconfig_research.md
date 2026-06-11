# Research: sources/lttng-modules/src/tests/Kconfig

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/tests/Kconfig`
Kconfig option for the trace clock test plugin.

Important symbols/configuration:
`config LTTNG_CLOCK_PLUGIN_TEST`
`tristate`, default `m`, depends on `LTTNG`.
Help text says it freezes time at 1 KHz for regression tests and is intended for use with the `lttng-tools` test suite.

Dependencies and integration:
Controls whether the clock-plugin test module is built/loadable.

Risks/study notes:
Enabling it changes trace clock behavior system-wide for LTTng when loaded.
