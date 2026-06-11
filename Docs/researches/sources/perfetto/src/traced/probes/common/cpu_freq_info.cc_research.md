# Research: sources/perfetto/src/traced/probes/common/cpu_freq_info.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/common/cpu_freq_info.cc`
Builds an indexed view of per-CPU available and boost frequencies by scanning a sysfs CPU directory, reading `scaling_available_frequencies` and `scaling_boost_frequencies`, and storing sorted `(cpu,freq)` pairs in flattened vectors. `GetFreqs()` returns pointer ranges into `frequencies_`, `GetCpuFreqIndex()` returns a 1-based global index with `0` as “not found,” and `ReadCpuCurrFreq()` refreshes current frequencies for all configured CPUs from `scaling_cur_freq`. Risks are reliance on sysfs layout and `dirent.d_type`; missing files or parse failures degrade to empty/zero data rather than hard failure.
