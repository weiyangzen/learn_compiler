# Research: sources/perfetto/src/traced/probes/android_aflags/android_aflags_data_source.h

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_aflags/android_aflags_data_source.h`
- Purpose: declares the probe, including exposed protected state/methods used by tests.
- Important fields: non-blocking output pipe, subprocess handle, accumulated output buffer, poll period, pending flush callback queue, and weak-pointer factory. The header shows this data source is asynchronous and subprocess-backed rather than file- or socket-backed.
