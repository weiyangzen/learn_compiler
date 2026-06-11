# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/sched_blocked_proto.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/sched_blocked_proto.py`
Synthetic sched-blocked trace. It creates runnable-to-uninterruptible sched transitions followed by `sched_blocked_reason` events, with and without `io_wait`, plus an `unblock_pid`. Integration role is input for blocked-reason parsing into `thread_state` rows. Risk: timing is tight (`sched` then blocked_reason 1ns later), so parser ordering assumptions matter.
