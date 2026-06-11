# Research: sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/reused_thread_print.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/process_tracking/reused_thread_print.py`
- Purpose: synthetic TID reuse case around atrace begin/end matching and thread identity reuse.
- Important symbols: original process `11` emits `atrace_begin/end`, exits, then TID `11` is reused via `add_newtask(... flags=CLONE_THREAD)` and renamed to `true_name`; begin on parent TID `10`, end on reused TID `11`.
- Dependencies/integration: mixes process tracking and atrace synchronization semantics.
- Risks/study notes: explicitly encodes “abuse” of sync events across threads; high-value regression case for UTID reuse and slice closure behavior.
