# Research: sources/lttng-modules/include/wrapper/trace-clock.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/trace-clock.h`
Trace-clock abstraction over kernel trace clock or a fallback monotonic clock. It provides read/freq/uuid/name/description accessors, bootstraps an NMI-safe fast path on some 64-bit kernels, and falls back to non-NMI-safe `ktime_get()` otherwise.
Important symbols are `trace_clock_read64`, `trace_clock_freq`, `trace_clock_uuid`, `trace_clock_name`, `trace_clock_description`, the global `lttng_trace_clock`, and per-CPU `lttng_last_timestamp` under `LTTNG_USE_NMI_SAFE_CLOCK`. Risks are clock monotonicity under concurrency, NMI limitations on fallback kernels, and subtle kernel-version exclusions for known broken fast-clock implementations.
