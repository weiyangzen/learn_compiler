# Research: sources/newlib-cygwin/winsup/cygwin/select.cc

## Purpose
This file implements Cygwin's POSIX `select`/`pselect` behavior over Windows wait primitives and Cygwin file-handler classes. It converts fd sets into `select_record` chains, delegates readiness probing to each `fhandler_*` implementation, waits on Windows handles, timers, message queues, cancellation events, and signal events, then reconstructs the result fd sets.

## Important APIs/data structures
- Exported APIs: `pselect` and `cygwin_select`.
- Core internal functions: static `select`, `select_stuff::test_and_set`, `select_stuff::wait`, `select_stuff::poll`, `select_stuff::cleanup`, and `select_stuff::destroy`.
- Per-descriptor state is represented by `select_record`, with `read_selected`, `write_selected`, `except_selected`, readiness flags, `h`, `fh`, `startup`, `peek`, `verify`, and `cleanup` callbacks.
- `select_stuff` owns the linked list plus device-specific helper state for pipes, FIFOs, consoles, PTYs, sockets, DSP devices, and Windows message handles.
- Readiness helpers include `pipe_data_available`, `peek_pipe`, `peek_fifo`, `peek_console`, `peek_pty_slave`, `peek_serial`, `peek_socket`, `peek_windows`, `peek_signalfd`, `peek_timerfd`, and `peek_dsp`.

## Control flow
`cygwin_select` converts `timeval` to `timespec` and calls `pselect`. `pselect` optionally swaps the calling thread signal mask, converts the timeout to microseconds, validates `maxfds`, and calls the internal `select`.

The internal `select` copies incoming fd sets, builds a fresh `select_record` list with `test_and_set`, and either polls immediately or calls `select_stuff::wait`. `wait` always includes a signal-arrival handle, may include a pthread cancellation event, creates a waitable timer for finite timeouts, starts device-specific helper threads where needed, and waits through `WaitForMultipleObjects` or `MsgWaitForMultipleObjectsEx` when Windows message handles are present.

After wakeup, `wait` handles signal interruption by running the signal handler path and returning `EINTR`, handles cancellation, timeout, or failed waits, and otherwise asks matching records to `verify` readiness. The outer loop then calls `poll` to rebuild fd sets from current readiness flags. If a wakeup yields no ready descriptors, it recalculates the remaining timeout and loops until ready, timed out, signalled, or errored. Cleanup and destruction run after each iteration.

## Dependencies
The file depends on Cygwin's fd table (`cygheap->fdtab`), `fhandler` classes, signal machinery (`sigproc.h`, `_my_tls`, `wait_signal_arrived`), pthread cancellation, clock/timer support, Windows APIs (`WaitForMultipleObjects`, `MsgWaitForMultipleObjectsEx`, `NtCreateTimer`, `NtSetTimer`, `PeekNamedPipe`, console and serial APIs), Winsock, and Cygwin path/security/runtime headers.

## Integration points
Each `fhandler_*::select_read/write/except` method installs callbacks into the current `select_record`, so adding a new fd type requires implementing these methods consistently. `signalfd` selection depends on `my_pendingsigs_evt` maintained by `sigproc.cc`. Socket readiness depends on `fhandler_socket_wsock::evaluate_events` and per-socket event handles. PTY, FIFO, pipe, console, and DSP support create temporary helper `cygthread`s that wake the main wait handle.

## Risks
Readiness is inherently race-prone because Windows handles do not map directly to POSIX fd readiness; the code compensates with verification callbacks and repeated polling. Helper threads and cleanup callbacks must be paired carefully to avoid stale handles or blocked helper threads. Finite timeouts are recalculated from realtime, so clock changes can influence the remaining wait. The file contains duplicated lines in places, which may be harmless copy artifacts but makes auditing harder. `MAXIMUM_WAIT_OBJECTS` limits are handled, but large fd sets can still fail with `EINVAL`.

## Test/build signals
Useful validation should cover `select`/`pselect` on pipes, FIFOs, PTYs, consoles, sockets, serial devices, signalfd, timerfd, Windows message fds, timeout zero, finite timeout, infinite timeout, signal interruption, and pthread cancellation. Build signals include successful compilation against `select.h` and all referenced `fhandler_*` select methods. Runtime regression tests should check returned fd bits, timeout clearing semantics, EBADF propagation, EINTR behavior, and high-fd-set behavior near Windows wait-object limits.
