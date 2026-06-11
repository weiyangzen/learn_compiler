# Research: sources/systemtap/runtime/linux/timer.c

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/timer.c`
- Implements high-resolution timer helpers for `struct stap_hrtimer_probe`.
- `_stp_hrtimer_init()` caches timer resolution; `_stp_hrtimer_get_interval()` computes the next interval with optional random jitter; `_stp_hrtimer_update()` advances the expiration; `_stp_hrtimer_start/create/cancel/delete()` wrap kernel hrtimer APIs.
- Randomization uses `get_random_bytes` and `_stp_mod64`; interval is clamped to at least `stap_hrtimer_resolution`.
- Integration role: backs probe types that fire periodically in kernel context.
- Risks/study notes: jitter arithmetic mixes signed/unsigned values carefully but densely; older-kernel API differences are mostly hidden in `timer.h`.
