# Research: sources/lttng-modules/include/counter/counter-api.h

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/include/counter/counter-api.h`
- Purpose: inline implementation of counter increment/add paths over per-CPU and/or per-channel layouts.
- Key symbols/config: `__lttng_counter_add`, `__lttng_counter_add_percpu`, `__lttng_counter_add_per_channel`, `lttng_counter_add/inc/dec`; uses `cmpxchg_local`/`cmpxchg`, overflow/underflow bitmaps, and `global_sum_step` spill to channel counters.
- Dependencies/integration: depends on `counter.h`, `counter-internal.h`, Linux percpu/bitops/compiler wrappers, and config/type definitions; this is the hot-path API visible to kernel instrumentation code.
- Risks/study notes: behavior is width-specialized and heavily preprocessor-dependent (`BITS_PER_LONG == 64` for 64-bit counters); `alloc` and `sync` parameters are partially passed through but sync choice is not visibly used in atomics here, so broader semantics likely live elsewhere.
