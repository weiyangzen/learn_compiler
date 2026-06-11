# Research: sources/sysprof/src/libsysprof/tests/ninja-to-marks.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/ninja-to-marks.c`
- CLI utility that converts `ninja` log files into a Sysprof capture containing marks.
- Important flow: reads tab-separated ninja log lines, converts millisecond-ish values into nanoseconds, writes marks with group `"ninja"`, and fixes capture time range via `_sysprof_capture_writer_set_time_range()`.
- Risks/study notes: ignores malformed lines and comment lines; output file is hard-coded as `ninja.log.syscap`.
