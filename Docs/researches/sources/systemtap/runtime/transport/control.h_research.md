# Research: sources/systemtap/runtime/transport/control.h

Source group: `group-007659-c4991542184f`
Grouped report: `Docs/researches/groups/group-007659-c4991542184f_research.md`

## `sources/systemtap/runtime/transport/control.h`
- Purpose: shared declarations for the control transport implementation.
- Important symbols/config:
  - Queue/waitqueue declarations: `_stp_ctl_ready_q`, `_stp_ctl_ready_lock`, `_stp_ctl_wq`.
  - Buffer struct: `struct _stp_buffer { list, len, type, buf[...] }`.
  - File/proc ops declarations: `_stp_ctl_fops_cmd`, optional `_stp_ctl_proc_ops_cmd`.
  - Prototypes for send/log/register/fs-hook helpers.
- Dependencies: Linux spinlock/list primitives and `stp_helper_lock.h`.
- Integration role: minimal interface boundary between generic control logic and backend-specific fs registration code.
- Risks:
  - Declares several globals as `static`, matching the inclusion-based build style; this is not a normal standalone header API.
- Study notes: mostly useful to see the control-buffer schema and the fs hook surface.
