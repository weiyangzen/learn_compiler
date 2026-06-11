# Research: sources/systemtap/runtime/linux/timer_compatibility.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/timer_compatibility.h`
- Compatibility wrapper for pre/post Linux 4.15 classic timer APIs.
- Defines `stp_timer_callback_parameter_t` as either `struct timer_list *` or `unsigned long`, and emulates `timer_setup()` on old kernels with `init_timer`, `.function`, and `.data`.
- Integration role: lets timer callback code use the new setup idiom even on old kernels.
- Risks/study notes: emulated `timer_setup` rejects nonzero flags via `BUILD_BUG_ON_ZERO`, so newer flagful behaviors are intentionally unsupported.
