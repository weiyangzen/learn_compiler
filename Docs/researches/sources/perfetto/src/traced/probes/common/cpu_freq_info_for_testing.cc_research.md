# Research: sources/perfetto/src/traced/probes/common/cpu_freq_info_for_testing.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/common/cpu_freq_info_for_testing.cc`
Constructs a synthetic `/sys/devices/system/cpu` subset in a temp directory, including two CPUs, available/boost frequencies, and current-frequency files. `GetInstance()` simply returns a `CpuFreqInfo` rooted at that temp tree. Integration role is fixture support for deterministic parsing/indexing tests without host sysfs dependence.
