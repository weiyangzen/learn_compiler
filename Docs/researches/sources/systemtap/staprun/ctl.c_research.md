# Research: sources/systemtap/staprun/ctl.c

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/ctl.c`
Purpose: open and manage the module control channel (`.cmd`) plus the relay base directory fd used for privilege-passing to `stapio`.

Important symbols/configuration:
- `CTL_CHANNEL_NAME` is fixed to `.cmd`.
- `init_ctl_channel()`:
  - finds module directory in `/sys/kernel/debug/systemtap/<name>` or `/proc/systemtap/<name>`
  - stores directory fd in global `relay_basedir_fd`
  - checks permissions with `faccessat`
  - opens `.cmd` via `openat_cloexec` into global `control_channel`
- `close_ctl_channel()` closes only `control_channel`.

Dependencies:
- Requires `HAVE_OPENAT`; file hard-errors otherwise.
- Uses globals from `common.c`/`staprun.h`: `control_channel`, `relay_basedir_fd`.
- Depends on debugfs or procfs runtime layout created by the kernel module.

Integration role:
- Gatekeeper for both `staprun` and `stapio` attachment/setup.
- The retained directory fd is later forwarded as `-F<fd>` to `stapio`, avoiding pathname re-resolution after privilege changes.

Risks:
- `close_ctl_channel()` leaves `relay_basedir_fd` open by design; callers must understand fd lifetime.
- Path discovery is fixed to debugfs/procfs conventions; any kernel-side layout change breaks attach/remove flow.
- Permission check uses real uid/gid access semantics via `faccessat`, which is intentional for ownership enforcement but easy to misread.

Study notes:
- Comments reference bug history (`PR14245`, `PR26665`, `PR23512`), which explains why this code keeps a directory fd instead of only reopening by path.
