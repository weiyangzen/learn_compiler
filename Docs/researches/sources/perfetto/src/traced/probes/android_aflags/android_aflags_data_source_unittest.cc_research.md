# Research: sources/perfetto/src/traced/probes/android_aflags/android_aflags_data_source_unittest.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_aflags/android_aflags_data_source_unittest.cc`
- Purpose: unit tests for successful proto emission, subprocess failure handling, invalid base64 handling, and flush semantics.
- Study notes: the test subclass fakes completed subprocesses by seeding `aflags_output_` and `aflags_process_`, making this a useful guide to the probe’s state machine without needing a real `aflags` binary.
