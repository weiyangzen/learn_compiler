# Research: sources/perfetto/src/traced/probes/android_cpu_per_uid/android_cpu_per_uid_data_source.h

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_cpu_per_uid/android_cpu_per_uid_data_source.h`
- Purpose: declares the CPU-per-UID probe and its private scheduling/writing helpers.
- Study notes: fields make the lifecycle explicit: `task_runner_`, `writer_`, `poller_`, `first_time_`, and weak-pointer scheduling for periodic polling.
