# Research: sources/perfetto/src/traced/probes/power/linux_power_sysfs_data_source.h

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/power/linux_power_sysfs_data_source.h`
Declares `LinuxPowerSysfsDataSource` and nested `BatteryInfo`, encapsulating sysfs discovery and per-battery reads. Important API surface: getter methods for counters, `GetBatteryName`, `num_batteries`, `Start`, `Flush`, and private `Tick`/`WriteBatteryCounters`; state is minimal: poll period, `writer_`, `battery_info_`, task runner, weak factory. Integration role is the non-Android power probe registered by `ProbesProducer`; study note: comment says energy counter is in µWh but method name is `GetEnergyCounterUah`, which is a naming mismatch worth remembering.
