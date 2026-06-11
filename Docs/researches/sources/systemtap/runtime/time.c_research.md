# Research: sources/systemtap/runtime/time.c

Source group: `group-007659-c4991542184f`
Grouped report: `Docs/researches/groups/group-007659-c4991542184f_research.md`

## `sources/systemtap/runtime/time.c`
- Purpose: runtime wall-clock time source. Uses `ktime_get_real_fast_ns()` when available, otherwise maintains per-CPU cycle-to-real-time calibration with timers and optional cpufreq notifications.
- Important symbols/config:
  - Fast path: `_stp_init_time`, `_stp_kill_time`, `_stp_gettimeofday_ns` become trivial wrappers around `ktime_get_real_fast_ns`.
  - Fallback state: `stp_time_t` with `seqlock`, `base_ns`, `base_cycles`, `freq`, `timer`, `is_valid`.
  - Calibration/update helpers: `__stp_get_freq`, `__stp_ktime_get_real_ts`, `__stp_time_local_update`, `__stp_time_timer_callback`, `__stp_init_time`.
  - CPUFreq integration: `__stp_time_cpufreq_callback`, `__stp_constant_freq`.
  - Reader: `_stp_gettimeofday_ns()` interpolates current time from cycle delta.
- Dependencies: kernel time APIs, timers, per-cpu allocation, `get_cycles()`, cpufreq notifier APIs, optional architecture-specific clock semantics.
- Integration role: gives probes a low-dependency real-time source even on older kernels lacking modern fast ns APIs.
- Risks:
  - Fallback mode is approximation-based and architecture-specific; comments call out Xen/ARM caveats and seqlock timeout behavior.
  - CPU hotplug handling relies on `is_valid` and original allocation decisions; not every possible CPU necessarily has initialized timer state.
  - Reader uses preemption/seqlock timing assumptions that are fragile in unusual contexts.
- Study notes: first check whether `STAPCONF_KTIME_GET_REAL_FAST_NS` is enabled; the rest of the file is only for older kernels.
