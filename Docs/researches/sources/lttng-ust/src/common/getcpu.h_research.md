# Research: sources/lttng-ust/src/common/getcpu.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/getcpu.h`
- Provides the fast-path CPU selection helper used by per-CPU ring buffers and other CPU-affine logic.
- Key symbol is external ABI variable `lttng_ust_get_cpu_sym`, a function pointer override set by plugin/API code; `lttng_ust_get_cpu()` loads it with `CMM_LOAD_SHARED` and falls back to `lttng_ust_get_cpu_internal()`.
- Platform logic is compile-time split: Valgrind builds force CPU 0, Linux uses `sched_getcpu()` or `syscall(__NR_getcpu)`, FreeBSD/Cygwin always return 0.
- Integration role is small but critical: wrong values steer writers to wrong per-CPU buffers. Study the fallback semantics and the cost/accuracy tradeoff of returning CPU 0 on unsupported/error paths.
