# Research: sources/perfetto/src/traced/probes/power/BUILD.gn

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/power/BUILD.gn`
Defines `source_set("power")` for Android and Linux power probes plus a unit-test target for the sysfs implementation. Key deps are `..:data_source`, tracing core, power-related protobuf zero-copy targets, `android_internal:lazy_library_loader`, and base/test support; exported sources are `android_power_data_source.*` and `linux_power_sysfs_data_source.*`. Integration role is build wiring for `src/traced/probes/power`; study note: only the Linux sysfs path has unit tests in this subset.
