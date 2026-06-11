# Research: sources/perfetto/src/traced/probes/common/cpu_freq_info_unittest.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/common/cpu_freq_info_unittest.cc`
Verifies `GetFreqs()` ordering and `GetCpuFreqIndex()` numbering against the synthetic two-CPU tree. Coverage confirms empty ranges for absent CPUs and the global 1-based indexing behavior across CPU boundaries. Risk gap: `ReadCpuCurrFreq()` is not tested here, so refresh semantics and host CPU-count interactions remain unexercised.
