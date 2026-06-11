# Research: sources/lttng-modules/include/wrapper/tracepoint.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/tracepoint.h`
Compatibility wrapper around kernel tracepoint declaration/definition macros and tracepoint pointer dereference. It handles the `DECLARE_TRACE_EVENT` split introduced in kernel 6.16 and the `DEFINE_TRACE` signature change in 5.10.
Important symbols are `LTTNG_DECLARE_TRACE_EVENT`, `LTTNG_DEFINE_TRACE`, and `lttng_tracepoint_ptr_deref`. Integration role is foundational for the LTTng tracepoint declaration macros.
