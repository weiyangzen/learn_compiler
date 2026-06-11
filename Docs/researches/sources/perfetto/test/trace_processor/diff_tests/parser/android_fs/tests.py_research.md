# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android_fs/tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android_fs/tests.py`
Purpose: minimal parser test for paired `android_fs_dataread_start`/`android_fs_dataread_end` ftrace events becoming a slice named `android_fs_data_read`. Important configuration is inline `TextProto` instead of a file trace, with matching `bytes`, `ino`, and `offset` fields across start/end. Dependency surface is just the diff-test harness and the generic `slice` table. Study note: this is a duration-correlation test, not a rich-args test; regressions in metadata extraction could pass while pairing logic fails or vice versa.
