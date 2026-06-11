# Research: sources/systemtap/runtime/linux/stp_tracepoint.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/stp_tracepoint.h`
- Front-end macro layer hiding kernel tracepoint callback ABI differences.
- Main knobs: `STAPCONF_TRACEPOINT_HAS_DATA` and `STAPCONF_TRACEPOINT_STRINGS`. Depending on config, `STP_TRACE_ENTER`, `STP_TRACE_REGISTER`, and `STP_TRACE_UNREGISTER` either use direct kernel helpers or the local `stp_tracepoint_probe_register()` indirection.
- Includes type-checked wrappers via `check_trace_callback_type_##name(fn)` when using string-indirect registration.
- Integration role: generated probe code can register tracepoint handlers uniformly across old/new kernels.
- Study note: defines `intptr_t` as `long` locally, which is a small but visible portability assumption.
