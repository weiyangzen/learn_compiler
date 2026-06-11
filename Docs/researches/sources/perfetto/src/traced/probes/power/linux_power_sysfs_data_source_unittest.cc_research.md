# Research: sources/perfetto/src/traced/probes/power/linux_power_sysfs_data_source_unittest.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/power/linux_power_sysfs_data_source_unittest.cc`
Tests `BatteryInfo` against temporary directory trees, validating discovery of real batteries, HID battery-reporting devices, multi-battery handling, `energy_now`, and `voltage_now`. Dependencies are `base::TmpDirTree` and direct `BatteryInfo` construction with a fake power-supply root. Integration role is narrow but useful: it proves sysfs parsing behavior independently of scheduling/trace writing; risk/study note: it does not exercise emitted protobuf fields, packet naming for multiple batteries, or the average-current write bug in the data source.
