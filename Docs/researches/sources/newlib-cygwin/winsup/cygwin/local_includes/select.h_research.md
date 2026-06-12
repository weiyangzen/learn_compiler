# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/select.h

Purpose: Declares Cygwin's internal `select`/poll coordination structures. It connects POSIX fd sets to fhandler-specific readiness probes, helper threads, Windows events, and cleanup paths.

Important APIs/data structures: `fh_select_data_serial` stores per-serial event/overlapped data. `select_record` represents one fd and selected directions, readiness flags, error state, Windows-handle flag, fhandler pointer, TLS pointer, function pointers for startup/peek/verify/cleanup, linked-list next pointer, and optional per-fhandler data. `select_info` and derived console/pipe/fifo/socket/dsp structs hold helper-thread state; socket info also tracks wait handles and serial numbers. `select_stuff` owns the record list, device-specific singleton helpers, state flags, and methods for `test_and_set`, `poll`, `wait`, `cleanup`, and `destroy`.

Control flow: `cygwin_select` builds records, starts fhandler-specific polling support, waits for readiness or timeout/signal, verifies fd sets, records errno through `set_select_errno`, and cleans device-specific helpers. `pipe_data_available` reports pipe readiness with `PDA_*` results.

Dependencies: Relies on `fd_set`, Windows `HANDLE`/`OVERLAPPED`, `fhandler_base`, `_cygtls`, `cygthread`, `errno`, and Cygwin's fhandler-specific select callbacks.

Integration points: POSIX `select`, `poll`-like internals, console/pipe/fifo/socket/DSP fhandlers, and pipe readiness helpers use this contract.

Risks: Each fhandler callback must keep `read_ready`, `write_ready`, and `except_ready` consistent with selected directions. Cleanup must run for helper threads and overlapped state. Windows handles and POSIX fds are mixed in one record, so verification must reject stale descriptors.

Test/build signals: Runtime signals include select on regular fds, pipes, FIFOs, sockets, consoles, serial fds, invalid/closed fds, timeouts, signal interruption, and exception-on-write behavior.
