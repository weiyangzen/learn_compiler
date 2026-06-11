# Research: sources/systemtap/runtime/linux/stat_runtime.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/stat_runtime.h`
- Runtime support for per-CPU statistical accumulators. Defines `Stat` as a heap object containing histogram metadata, an aggregate `stat_data *`, and per-CPU `stat_data`.
- `_stp_stat_alloc()` allocates the wrapper, aggregate buffer, and per-CPU area; `_stp_stat_free()` reverses it.
- CPU access macros are RT-aware: `STAT_GET_CPU()` uses `raw_smp_processor_id()` on PREEMPT_RT kernels, otherwise `smp_processor_id()`.
- Integration role: backs statistics/maps code that needs fast per-CPU collection plus aggregate reads.
- Risks/study notes: no locking here (`STAT_LOCK/UNLOCK` are no-ops), so callers must rely on per-CPU isolation or external synchronization.
