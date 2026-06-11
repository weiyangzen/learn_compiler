# Research: sources/perfetto/src/traced/probes/android_log/android_log_data_source_unittest.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_log/android_log_data_source_unittest.cc`
- Purpose: validates parsing and filtering for textual and binary Android log events, command-string generation, and stats packet emission.
- Study notes: these tests are the best concrete specification for expected socket command syntax, supported log ids, text/binary payload decoding, and filter semantics.
