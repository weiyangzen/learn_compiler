# Research: sources/perfetto/test/trace_processor/diff_tests/parser/ftrace/kernel_trackevent_tests.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/ftrace/kernel_trackevent_tests.py`
Purpose: validates mapping of custom kernel TRACE_EVENT payloads into Perfetto thread/process/cpu/custom tracks plus slices, instants, and counters. Important symbols are the track types (`kernel_trackevent_thread_slice`, `...process_slice`, `...process_counter`, `...cpu_counter`, `...custom_counter`) and dimension args extracted from `dimension_arg_set_id`; the large header comment documents the source tracepoint ABI being exercised. Dependency is a real `ftrace_kernel_trackevent.pftrace` fixture. Study note: the file is effectively both a parser test and a compact spec for how kernel trackevent scoping fields should map into Perfetto track identities.
