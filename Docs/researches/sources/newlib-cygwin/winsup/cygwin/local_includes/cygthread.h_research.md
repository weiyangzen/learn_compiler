# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygthread.h

## Purpose

`cygthread.h` declares Cygwin's internal thread wrapper used for helper threads and asynchronous internal work. It wraps Windows thread handles, synchronization events, lifecycle flags, argument storage, and debug naming.

## Important APIs and Data Structures

- `LPVOID_THREAD_START_ROUTINE` is a noreturn helper-thread function type taking `void *`.
- `cygthread` stores in-use state, thread ID, thread handle, events, stack pointer, name, function pointer, argument payload, freerange status, and detach notification handle.
- Constructors support normal `LPTHREAD_START_ROUTINE` starts and noreturn helper starts queued through APC-based `async_create()`.
- Lifecycle methods include `create()`, `terminate_thread()`, `detach()`, `release()`, `auto_release()`, `zap_h()`, `terminate()`, and `init()`.
- Utility methods include `stub()`, `simplestub()`, `callfunc()`, `freerange()`, `name()`, `thread_handle()`, `SetThreadPriority()`, and `operator HANDLE()`.

## Control Flow

Constructors capture the target function and argument, then either create the thread immediately or queue an APC to create it asynchronously on the current thread. The thread starts in `stub()` or `simplestub()`, calls `callfunc()`, and later releases or detaches resources. Static state tracks the main thread ID and process-exit termination behavior.

## Dependencies

The header depends on Windows thread, APC, event, and priority APIs; debug build macros; and Cygwin allocation/operator-new implementation for `cygthread`.

## Integration Points

`cygthread` is used by TLS (`cygtls.h`) and internal subsystems that need detached helper threads, input queue threads, or signal/process support work. `cygself` is defined as `NULL`, providing a conventional self-thread marker for callers.

## Risks

Thread handle ownership is subtle: detach, release, notification handles, and `zap_h()` must agree on who closes handles. APC-based creation depends on the current thread entering an alertable state. Noreturn routines are cast to `LPTHREAD_START_ROUTINE`, so implementations must obey the expected lifecycle. Termination during process exit can race with debug tracking and TLS cleanup.

## Test and Build Signals

Build signals include Windows thread type compatibility and successful debug/non-debug compilation. Runtime signals include helper threads starting with correct names, proper detach notifications, no leaked thread handles, successful priority changes, and clean shutdown through `cygthread::terminate()`.
