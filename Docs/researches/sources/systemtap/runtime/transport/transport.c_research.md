# Research: sources/systemtap/runtime/transport/transport.c

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/transport/transport.c`
- Purpose: top-level transport orchestration for control channel, relay transport, lifecycle transitions, notifier registration, and startup/shutdown sequencing.
- Important symbols: `_stp_transport_state` gates one-time start/exit paths; `_stp_transport_fs_init()` chooses procfs vs debugfs based on lockdown and compile-time forcing; `_stp_handle_start()` runs module init in response to `STP_START`; `_stp_handle_kallsyms_lookups()` resolves needed unexported symbols late; `_stp_cleanup_and_exit()` performs one-time probe shutdown and notification; `_stp_attach()`/`_stp_detach()` manage ctl attachment state and timer; `_stp_transport_init()` bootstraps buffers, filesystem transport, control channel, print buffers, self-module metadata, and initial `STP_TRANSPORT`.
- Dependencies/config: directly includes `relay_v2.c`, `debugfs.c`, `procfs.c`, and `control.c`; depends on kernel notifier APIs, uid/gid compat, lockdown checks, and many STAP compatibility probes.
- Integration role: this is the runtime transport hub tying together command messaging, trace data, symbol setup, panic handling, and filesystem exposure.
- Risks/study notes: state transitions are atomic but spread across timer callbacks, control writes, and module unload paths; many globals here are shared cross-file because this file textually includes other transport sources.
