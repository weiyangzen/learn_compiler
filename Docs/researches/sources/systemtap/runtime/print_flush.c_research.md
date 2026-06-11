# Research: sources/systemtap/runtime/print_flush.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/print_flush.c`
Implements `__stp_print_flush(struct _stp_log *log)`, which frames buffered text as `_stp_trace` PDUs and pushes it through transport reservation/commit callbacks. Dependencies are transport APIs (`_stp_data_write_reserve`, `_stp_data_write_commit`, `_stp_data_entry_data`), tracing metadata (`STAP_TRACE_MAGIC`, `_stp_seq_inc`), and `_stp_transport_failures`. Integration role is the final bridge from per-probe print buffering to transport output; risks are partial-message truncation when later reserves fail, reliance on receiver resynchronization after framing loss, and `no_flush` mode silently marking buffers full instead of sending.
