# Research: sources/systemtap/staprun/mainloop.c

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/mainloop.c`
Purpose: main `stapio` event loop: control-channel protocol handling, signal-driven shutdown, daemonization, child-command coordination, namespace fd handoff, and monitor/stdin integration.

Important symbols/configuration:
- Global state: `ncpus`, `pending_interrupts`, `target_pid_failed_p`.
- Signal handlers:
  - `interrupt_handler()` increments pending exits, with `SIGQUIT` forcing detach semantics via `load_only`.
  - `chld_proc()` observes `-c` child exit and sends `STP_EXIT`.
- `system_cmd()` double-forks and `execlp("sh", "-c", cmd)` for module-triggered `system()` requests.
- `init_stapio()` initializes control/relay, optional target command, daemon mode, and output redirection.
- `cleanup_and_exit()` closes relay/control state, optionally detaches, otherwise forks `staprun -d`.
- `stp_main_loop()` drives the protocol: `STP_READY`, `STP_OOB_DATA`, `STP_EXIT`, `STP_REQUEST_EXIT`, `STP_START`, `STP_SYSTEM`, `STP_TRANSPORT`, namespace messages.

Dependencies:
- `ctl.c`, `relay.c`, `monitor.c`, `start_cmd.c`, globals from `common.c`.
- Protocol structs/constants from `transport_msgs.h` via `staprun.h`.
- POSIX process/signal APIs, `tsearch` for warning dedup, `setns` syscall path for mount namespace restoration.

Integration role:
- This is the runtime coordinator once the module is loaded/attached. It bridges kernel control messages to user actions and relay startup.
- `STP_TRANSPORT` is the pivot point where relayfs readers start and namespace metadata is sent.

Risks:
- Signal and global-state interactions are subtle; repeated interrupts intentionally escalate from graceful exit to aggressive cleanup.
- `cleanup_and_exit()` shells out through `sh -c` to run `staprun -d`, which depends on careful quoting; `modname` is single-quoted but still worth auditing for shell-safety assumptions.
- Warning dedup uses an in-memory search tree with a fixed cap; beyond cap, dedup stops evolving.

Study notes:
- The protocol switch is the best map of kernel/userspace interaction.
- Namespace support is visible but only partially acted on here; actual kernel consumption is elsewhere.
