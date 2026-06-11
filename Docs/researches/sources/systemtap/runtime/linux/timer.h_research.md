# Research: sources/systemtap/runtime/linux/timer.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/timer.h`
- Declares the portable hrtimer probe structure and setup macros.
- Important symbols: `stap_hrtimer_resolution`, `struct stap_hrtimer_probe`, `hrtimer_return_t` compatibility typedef, `hrtimer_get_expires`/`set_expires` fallbacks, `HRTIMER_MODE_REL` rename shim, and `STP_HRTIMER_SETUP`.
- Integration role: ABI layer between runtime code and changing kernel hrtimer interfaces.
- Study note: stores probe metadata (`const struct stap_probe *probe`, interval, randomness, enabled flag) alongside the kernel timer object.
