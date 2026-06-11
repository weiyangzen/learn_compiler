# Research: sources/perfetto/src/traced/probes/power/linux_power_sysfs_data_source.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/power/linux_power_sysfs_data_source.cc`
Implements `linux.sysfs_power` by discovering present battery-like devices under `/sys/class/power_supply` and periodically emitting `battery` trace packets. Core pieces are nested `BatteryInfo`, `ReadFileAsInt64`, `Start`/`Tick`, and `WriteBatteryCounters`; per-battery fields come from `charge_now`, `energy_now`, `voltage_now`, `capacity`, `current_now`, and `current_avg`. Dependencies are plain sysfs/proc-style file access, `TraceWriter`, and task scheduling; risks/study notes: there appears to be a bug where average current writes `set_current_ua` instead of a distinct average-current field, directory iteration order is not stabilized, and missing files silently yield partial packets.
