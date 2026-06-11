# Research: sources/systemtap/runtime/linux/stap-hw-breakpoint.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/stap-hw-breakpoint.h`
- Utility layer for hardware breakpoint/watchpoint registration using perf/hw_breakpoint APIs.
- Core data structure: `struct stap_hwbkpt_probe`, which records kernel/user target class, registration state, access type, length, optional symbol, absolute address, and owning `stap_probe`.
- `stap_hwbkpt_init()` initializes `perf_event_attr` entries, resolves symbols via `kallsyms_lookup_name`, normalizes byte lengths to `HW_BREAKPOINT_LEN_*`, and registers kernel or user breakpoints depending on `STAPCONF_HW_BREAKPOINT_CONTEXT`.
- `stap_hwbkpt_exit()` cleanly unregisters successful registrations, distinguishing `unregister_wide_hw_breakpoint` vs `unregister_hw_breakpoint`.
- Risks/study notes: error reporting uses `rc` in some registration-failure messages without updating it from `IS_ERR`, so logs may be misleading. User registration depends on `_stp_target/_stp_orig_target` and current target task liveness.
