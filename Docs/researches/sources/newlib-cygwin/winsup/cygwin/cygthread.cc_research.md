# Research: sources/newlib-cygwin/winsup/cygwin/cygthread.cc

## Purpose

`cygthread.cc` implements Cygwin's internal helper-thread pool. These threads serve runtime tasks such as signal processing, AIO workers, select emulation, timers, pty helpers, and other interruptible Windows operations.

## Important APIs/Data Structures

- Static pool: `cygthread threads[64]` with `NTHREADS`.
- Static state: `cygthread::main_thread_id` and `cygthread::exiting`.
- Core methods: `operator new`, `init`, `create`, `stub`, `simplestub`, `callfunc`, `async_create`, `detach`, `terminate_thread`, `release`, `terminate`, `name`, and `operator HANDLE`.
- Per-thread fields used here include function pointer, argument storage, `arglen`, `ev`, `thread_sync`, `notify_detached`, `h`, `id`, `inuse`, `is_freerange`, `stack_ptr`, and debug name fields.

## Control Flow

`cygthread::init` records the main thread ID. Allocation searches the fixed pool for a free slot using `InterlockedExchange`; if exhausted, debug builds usually fatal unless freerange overflow is allowed.

`create` either reactivates an existing pool thread by signaling `thread_sync` or creates a new Windows thread running `stub` or `simplestub`. If the argument is copied by value, `create` waits for the worker to copy it before returning.

`stub` initializes `_my_tls._ctinfo`, creates synchronization events if needed, and loops forever. On each activation, it sets the Windows thread name, calls `callfunc`, marks completion by setting `ev`, optionally notifies a detached waiter, and waits on `thread_sync` for reuse. `simplestub` is used for freerange overflow threads and exits after one call.

`callfunc` selects the argument passing strategy: pass the `cygthread` itself for `cygself`, pass the raw pointer for zero-length args, or copy `arglen` bytes onto the worker stack and signal the creator. It then calls the stored function.

`detach` waits for thread completion, optionally also waiting for a signal handle. With a signal wait, it temporarily lowers the caller priority, uses the signal-arrived handle from TLS, and can forcibly terminate the helper thread if interruption wins. It resets or frees the `cygthread` record afterward.

`terminate_thread` suspends and terminates a helper thread when needed, closes handles, and releases or frees the record. `terminate` marks global shutdown.

## Dependencies

- Windows thread/event APIs: `CreateThread`, `WaitForSingleObject`, `WaitForMultipleObjects`, `SetEvent`, `ResetEvent`, `TerminateThread`, `SuspendThread`, `GetThreadContext`, `CloseHandle`, and priority APIs.
- Cygwin TLS and signal state: `_my_tls`, `wait_signal_arrived`, and `set_sig_errno`.
- Debug helpers: `thread_printf`, `debug_printf`, `system_printf`, `api_fatal`, and `SetThreadName`.
- Synchronization through interlocked operations and event handles.

## Integration Points

- Internal runtime components instantiate `cygthread` for blocking or interruptible work.
- `aio.cc` uses `cygthread` for AIO workers and waiter.
- Signal-aware detach logic integrates helper-thread waits with Cygwin signal interruption.
- `cygthread::name` feeds diagnostic output and thread-name lookup.
- Shutdown path calls `cygthread::terminate` from process exit.

## Risks

- Forced `TerminateThread` can leave external state inconsistent; the code tries to suspend first to avoid bad emulator states, but termination remains risky.
- Pool exhaustion is fatal in debug builds unless freerange override is enabled.
- Reuse depends on correct event reset/set ordering; stale `ev` or `thread_sync` state can misactivate a worker.
- Argument copying relies on creator/worker synchronization for stack lifetime.
- `detach` contains subtle signal timing behavior and special loops to avoid missing either completion or signal events.

## Test/Build Signals

- Runtime tests should create, reuse, detach, and overflow helper threads.
- Signal-interruption tests should exercise `detach(sigwait)` paths and verify `EINTR`.
- Debug builds expose erroneous activation, pool overflow, and protected handle issues through diagnostic output.
- Shutdown tests should confirm `cygthread::terminate` prevents further unsafe waits during exit.
