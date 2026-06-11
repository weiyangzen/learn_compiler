# Research: sources/systemtap/tapset-timers.cxx

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/tapset-timers.cxx`
- Purpose: implements timer-based probes: jiffies timers, high-resolution timers, and profile timer hooks.
- Important symbols/config:
  - `timer_derived_probe`: jiffies/ms-based periodic probes with optional `randomize`.
  - `hrtimer_derived_probe`: ns/us/ms/s/hz-based probes, with interval limits `100us` to `1 day`.
  - `profile_derived_probe`: kernel profiling timer hook.
  - `timer_builder::build()` chooses among profile, jiffies, fallback basic timer, or hrtimer based on parameters, runtime mode, and kernel version.
- Dependencies:
  - Generated runtime helpers `timer.c`, plus kernel timer APIs and version checks.
  - Session info like `kernel_base_release`, `runtime_usermode_p()`, and exported symbol availability for profile mode.
- Integration role:
  - Jiffies timers emit a `stap_timer_probes[]` array and one callback that rearms the timer then runs the handler.
  - Hrtimers emit `stap_hrtimer_probes[]` and support on-the-fly condition refresh in kernel runtime.
  - Profile probes share one global callback that sequentially runs all profile handlers.
- Risks:
  - Backend behavior diverges significantly between kernel runtime and dyninst/usermode runtime; some variants are rejected outright.
  - Jiffies timers cap intervals and randomization to values fitting plain ints; hrtimer intervals are validated in nanoseconds.
  - Profile probes depend on old kernel hook APIs that may be unavailable or exclusive-use.
- Study notes:
  - The critical elaboration rule is the fallback from wall-clock units to hrtimer on kernels `>= 2.6.17`, otherwise to coarse jiffies-based timers.
  - `sort_for_bpf()` normalizes timer probe identity strings for BPF backend processing.
