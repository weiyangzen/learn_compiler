# Research: sources/systemtap/runtime/transport/relay_v2.c

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/transport/relay_v2.c`
- Purpose: main relayfs/debugfs/procfs trace transport implementation, including buffer lifecycle, wakeups, and write reservation.
- Important symbols: `_stp_relay_data` holds `rchan`, transport state, wakeup timer, and overwrite mode; `__stp_relay_switch_subbuf()` is a local copy of kernel relay logic with compatibility handling; `__stp_relay_file_open/read/poll()` wrap kernel relay file ops with SystemTap safety/optimization; `__stp_relay_callbacks` wires relay file creation/removal to procfs/debugfs; `_stp_data_write_reserve()` and `_stp_data_write_commit()` are the write-side API used by runtime printers.
- Dependencies/config: uses `relay_file_operations`, timer compat, uid/gid compat, kernel memory info, and procfs/debugfs selector globals from `transport.c`. Many `STAPCONF_*` branches adapt relay ABI drift.
- Integration role: included directly into `transport.c`; owns trace buffer allocation/open/flush/close and wakeup scheduling once a filesystem host has been chosen.
- Risks/study notes: multiple hotplug races are explicitly handled by checking for NULL per-CPU buffers; reader wakeup is timer-driven rather than immediate; memory accounting manually approximates relay allocations and depends on kernel layout assumptions.
