# Research: sources/perfetto/test/trace_processor/diff_tests/parser/ftrace/block_io_tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/ftrace/block_io_tests.py`
Purpose: tests pairing of `block_io_start` and `block_io_done` into a `block_io` slice on a dedicated track. Important symbols are track type `block_io`, track dimension arg `block_device`, and slice arg `sector`. Dependency is inline ftrace `TextProto`. Integration role: confirms that block I/O parsing uses track dimensions plus per-slice args rather than storing everything flat on the slice.
