# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_binder.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_binder.py`
Synthetic binder transaction/reply trace generator. It defines explicit process/thread IDs and uses `add_binder_transaction` twice so process A issues two transactions and processes B/C each host one reply. Dependencies are `synth_common` helpers and stdout protobuf serialization. Integration role is feeding the `android_binder` metric test, not raw table assertions. Risk: comments indicate kernel-space/process-id alignment matters, so changing thread IDs would invalidate transaction attribution.
