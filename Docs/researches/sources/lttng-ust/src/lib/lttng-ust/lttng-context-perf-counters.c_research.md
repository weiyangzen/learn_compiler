# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-perf-counters.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-perf-counters.c`
- Purpose: integrates Linux perf counters as dynamic event contexts, with per-thread state and x86 `rdpmc` fast path when available.
- Important symbols: `struct lttng_perf_counter_field`, `struct lttng_perf_counter_thread_field`, `lttng_perf_lock/unlock`, `read_perf_counter_syscall`, `arch_read_perf_counter`, `setup_perf`, `get_thread_field`, `wrapper_perf_counter_read`, `lttng_add_perf_counter_to_ctx`, `lttng_perf_counter_init/exit`.
- Dependencies: `perf_event_open` syscall, `perf_event_mmap_page`, mmap/munmap, pthread TLS key destructors, URCU TLS nesting guard, ring-buffer context APIs.
- Integration role: dynamically allocates a context field for a named perf event and keeps per-thread perf FDs/mappings aligned with tracing threads and teardown.
- Risks: high complexity around signal masking, cancellation state, and nested locks; failure modes degrade to zero counts or `-ENODEV`; teardown correctness depends on UST lock + perf lock ordering; fast path is arch-specific and conditional on kernel support bits.
- Study notes: provider stores `event_field->type` as a shared static `uint64_t` integer type; the x86 path closes the FD after mapping if `rdpmc` is usable, otherwise keeps FD open for `read()` fallback.
