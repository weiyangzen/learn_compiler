# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/windows.cc

## Purpose

`windows.cc` implements `/dev/windows`, a Cygwin device that exposes the Windows GUI message queue through Unix-style open/read/write/ioctl operations. Reads receive `MSG` records from the current thread's queue, and writes post or send messages described by caller-provided `MSG` structures.

## Important APIs/Data Structures

- `fhandler_windows` derives from `fhandler_base` and stores a filter `HWND hWnd_` plus write method `method_`.
- `open()` forces binary mode.
- `read()` returns one `MSG` structure, blocking or polling according to fd nonblocking state.
- `write()` calls `PostMessageW` for `WINDOWS_POST` or `SendNotifyMessageW` for `WINDOWS_SEND`.
- `ioctl()` supports `WINDOWS_POST`, `WINDOWS_SEND`, and `WINDOWS_HWND`.

## Control Flow

Opening delegates to the base handler with text mode stripped. `write()` casts the input buffer to `MSG` and sends the described message to `ptr->hwnd`; failures use Windows error-to-errno conversion and success returns `sizeof(MSG)` regardless of the ignored write length.

`read()` requires a buffer large enough for `MSG`, then waits with `MsgWaitForMultipleObjectsEx` on the Cygwin signal event, optional pthread cancel event, and the Windows message queue. Signals can run handlers and retry or return `EINTR`; cancellation calls `pthread::static_cancel_self()`. When input is available, `PeekMessageW` removes a message matching `hWnd_` if set. `WM_QUIT` returns length 0, no message in nonblocking mode returns `EAGAIN`, and other failures use `__seterrno()`.

## Dependencies

The file depends on Windows user32 message APIs, Cygwin signal wait helpers, pthread cancellation events, errno conversion, and base fhandler open/ioctl behavior.

## Integration Points

`/dev/windows` integrates Windows event loops with Unix fd operations and select readiness. Callers can use ioctl to switch between post/send behavior or restrict reads to a specific window handle. It participates in Cygwin signal delivery and pthread cancellation during blocking reads.

## Risks

The API trusts that read and write buffers contain valid `MSG` storage. `write()` ignores the supplied length, so callers with undersized buffers can fault or send unintended data. Message queues are thread-affine in Windows, so behavior depends on the reading thread's queue. `SendNotifyMessageW` is asynchronous for cross-thread windows but can still differ from `PostMessageW`. `WM_QUIT` is represented as EOF-like length 0, which users must distinguish from errors.

## Test/Build Signals

Build signals include availability of Windows message constants and Cygwin thread/signal helpers. Runtime coverage should include open in binary mode, posting and sending to a test window, filtering by `WINDOWS_HWND`, invalid ioctl pointer handling, short read buffer `EINVAL`, blocking read interrupted by signal, pthread cancellation during read, nonblocking empty queue returning `EAGAIN`, `WM_QUIT` returning zero length, and select/poll readiness when messages are queued.
