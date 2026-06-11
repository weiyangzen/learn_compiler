# Research: sources/systemtap/runtime/transport/relay_compat.h

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/transport/relay_compat.h`
- Purpose: thin compatibility wrapper for relay/relayfs and timer APIs.
- Important symbols: includes either `<linux/relayfs_fs.h>` or `<linux/relay.h>`; `STP_TIMER_DELETE_SYNC()` abstracts `timer_delete_sync()` vs `del_timer_sync()`; `_stp_get_rchan_subbuf()` abstracts direct arrays vs percpu pointers for relay buffers.
- Dependencies/config: keyed by `CONFIG_RELAY*`, `STAPCONF_TIMER_DELETE_SYNC`, and `STAPCONF_RELAY_BUF_PER_CPU_PTR`.
- Integration role: shared low-level ABI shim used by transport, symbols panic dumping, and unwind-adjacent code that touches relay buffers.
- Risks/study notes: seemingly small macros here directly change how per-CPU relay buffers are dereferenced, so mismatched kernel feature detection would corrupt transport behavior.
