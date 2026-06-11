# Research: sources/perfetto/src/traced/probes/android_kernel_wakelocks/android_kernel_wakelocks_data_source.h

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_kernel_wakelocks/android_kernel_wakelocks_data_source.h`
- Purpose: declares the wakelock probe and its internal state.
- Study notes: header makes the model explicit: a name->`KernelWakelockInfo` map, monotonic id assignment, dynamic-library dependency, and task-runner-driven periodic sampling.
