# Research: sources/perfetto/src/traced/probes/common/cpu_freq_info.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/common/cpu_freq_info.h`
Declares the sysfs-backed frequency metadata reader with an overridable directory root for tests. Important design detail is the flattened storage plus `frequencies_index_` guard entries, which let callers treat per-CPU frequency tables as stable contiguous ranges without extra allocations. Study note: `ReadFile()` is private and non-virtual, so testability comes from injecting a fake directory tree, not from mocking I/O.
