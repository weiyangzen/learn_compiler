# Research: sources/lttng-modules/src/tests/Kbuild

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/tests/Kbuild`
Build manifest for test modules.

Important symbols/configuration:
Builds `lttng-test.o` from `probes/lttng-test.o`.
Optionally builds `lttng-clock-plugin-test.o` when `CONFIG_LTTNG_CLOCK_PLUGIN_TEST` is enabled.

Dependencies and integration:
Includes common LTTng build settings and adds the main include directory.

Risks/study notes:
Test artifacts are kernel modules, not user-space unit tests.
