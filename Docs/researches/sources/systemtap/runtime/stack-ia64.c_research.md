# Research: sources/systemtap/runtime/stack-ia64.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/stack-ia64.c`
IA-64 stack printer built on the kernel unwinder. `__stp_show_stack_sym` walks `unw_frame_info`, skipping until it reaches the current `REG_IP(regs)`, and `__stp_stack_print` seeds the walk via `unw_init_running`. Integration role is arch-specific fallback stack output; risk is limited control over `levels` and reliance on unwinder behavior rather than explicit frame bounds.
