# Research: sources/newlib-cygwin/winsup/cygwin/poll.cc

## Purpose

`poll.cc` implements POSIX `poll(2)` and `ppoll(2)` for Cygwin by translating `pollfd` arrays into `fd_set` inputs for Cygwin's `select` implementation. It also maps select results back into `revents`, including Cygwin socket edge cases.

## Important APIs/Data Structures

The public APIs are `poll(struct pollfd *fds, nfds_t nfds, int timeout)` and `ppoll(struct pollfd *fds, nfds_t nfds, const struct timespec *timeout_ts, const sigset_t *sigmask)`.

Important data structures are POSIX `struct pollfd`, temporary `fd_set` buffers for read/write/exception events, `struct timeval` for millisecond timeout conversion, and Cygwin fd table entries obtained through `cygheap->fdtab`.

## Control Flow

`poll` first scans all requested fds to find the highest descriptor, allocates three fd sets with `alloca`, clears them, and populates them from `POLLIN`, `POLLOUT`, and `POLLPRI`. Negative fd entries are ignored; non-negative closed entries get `POLLNVAL` and contribute to `invalid_fds`.

If every descriptor is invalid, `poll` returns the invalid count without calling select. If only some are invalid, it follows Linux-compatible behavior by forcing the timeout to zero before calling `cygwin_select`. After select, it returns errors/timeouts directly unless invalid descriptors already exist.

On success it rescans fds, converts selected read/write/exception bits into `revents`, treats descriptors closed during the wait or sockets with read shutdown as `POLLHUP`, and maps failed socket connects to `POLLIN | POLLERR` when input was requested. `ppoll` converts `timespec` to milliseconds, temporarily swaps the calling thread signal mask, calls `poll`, then restores the old mask.

## Dependencies

The implementation depends on `cygwin_select`, Cygwin fd-table access through `cygheap`, socket-specific `fhandler_socket_wsock` helpers, `set_errno`, `_my_tls.sigmask`, and `set_signal_mask`. It also depends on POSIX `poll.h`, `sys/param.h`, fd-set macros, and Cygwin exception wrappers for bad user pointers.

## Integration Points

This file adapts the POSIX poll API to the existing Cygwin select backend. It integrates with socket state to report failed nonblocking connects and half-closed sockets in a way callers expect from Linux-like `poll` behavior. `ppoll` integrates with thread-local signal masking to provide atomic mask replacement around the wait.

## Risks

The fd-set allocation size is driven by the largest fd value, so very large descriptor values can cause large stack allocation. Timeout conversion in `ppoll` reduces nanosecond precision to milliseconds and can overflow the `int` timeout for very large `timespec` values. The partial-invalid-fd behavior is compatibility-driven rather than strict POSIX wording.

Socket special cases are sensitive to fhandler behavior after select returns, especially if descriptors are closed concurrently by another thread.

## Test/Build Signals

Useful tests include polling readable pipes, writable descriptors, invalid fds, mixed valid and invalid fd arrays, negative fd entries, timeouts, interrupted waits, failed nonblocking socket connects, shutdown sockets, and `ppoll` with temporary signal masks. Build coverage should ensure `FD_SETSIZE 16384` and the select/fhandler headers agree on fd-set layout.
