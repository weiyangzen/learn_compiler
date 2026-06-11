# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/print_systrace_unsigned.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/print_systrace_unsigned.py`
Synthetic ftrace generator for unsigned field formatting in `to_ftrace`. It creates `kfree` and `kmalloc` events using both small integers and near-`u64`-max values to verify they print as unsigned decimal rather than signed negatives. Dependencies are `synth_common` ftrace helpers and systrace conversion code. Integration role is ABI-format correctness for raw event rendering. Risk: strongly tied to exact kernel field signedness assumptions noted in comments.
