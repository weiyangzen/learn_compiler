# Research: sources/newlib-cygwin/winsup/cygwin/cygtls.cc

## Purpose

`cygtls.cc` initializes and tears down Cygwin per-thread TLS state. It prepares `_cygtls` for normal threads, avoids premature setup during pthread stack switching, registers TLS with the cygheap, and cleans per-thread resources at exit or fork.

## Important APIs/Data Structures

- `_cygtls::call`, `_cygtls::call2`, `_cygtls::init_thread`, `_cygtls::fixup_after_fork`, `_cygtls::remove`, and `_cygtls::cleanup_early`.
- `san::leave` restores path-buffer counters and a TLS marker.
- TLS fields touched include `local_clib`, `stackptr`, `altstack`, `thread_id`, `initialized`, `errno_addr`, `locals`, `signal_arrived`, and wait-queue state.

## Control Flow

`_cygtls::call` reserves a pad-sized stack buffer and installs an `exception` guard, then calls `call2`.

`call2` initializes TLS unless the target function is `pthread_wrapper`, because pthread wrapper code has not yet switched to its final stack. It invokes the target function, removes TLS state, and exits the Windows thread unless the target is one of the main DLL CRT startup functions.

`init_thread` zeroes and initializes the TLS block when given a stack pointer, initializes newlib reentrancy state, disables the alternate signal stack, sets cleanup to `cleanup_early` when needed, records thread ID and errno storage, clears selected local fields, and registers the TLS object with `cygheap` unless the thread is a `cygthread` stub.

`fixup_after_fork` clears transient signal, select, timer, path-buffer, and wait-queue state in the fork child.

`remove` unregisters TLS from cygheap, removes wait queues and pending signals, closes the signal-arrived handle, deletes drive mappings, frees select/network buffers, destroys temporary path buffers, closes timer handles, and releases any mutex returned by `remove_tls`.

## Dependencies

- `cygtls.h`, `exception.h`, `create_posix_thread.h`, `cygheap`, `sigproc`, descriptor/path headers, and newlib `_reent` support.
- Windows APIs: `GetCurrentThreadId`, `CloseHandle`, `ExitThread`, and `NtClose`.
- Cygwin thread functions `dll_crt0_1`, `dll_dllcrt0_1`, `pthread_wrapper`, and `cygthread` stubs.

## Integration Points

- Called by startup and thread wrappers before executing runtime or user thread functions.
- Registers non-`cygthread` TLS in `cygheap` so process-wide TLS lists can be managed.
- Provides cleanup used by Cygwin signal handling, select, network functions, path buffers, and timers.
- Fork fixup prepares the child thread to continue from copied parent state safely.

## Risks

- TLS setup is stack-location sensitive; initializing around `pthread_wrapper` too early would bind TLS to the wrong stack.
- Resource cleanup is broad and must stay synchronized with fields added to `_cygtls::locals`.
- `remove` returns early in final exit state, so late-exit leaks are intentionally tolerated.
- Incorrect fork fixup can leave handles copied from the parent and used unsafely in the child.

## Test/Build Signals

- Thread lifecycle tests should verify TLS initialization, errno storage, and cleanup for main, pthread, and cygthread cases.
- Fork tests should exercise `fixup_after_fork` and absence of stale signal/select/timer handles.
- Signal and select tests are indirect indicators because they rely heavily on TLS local fields.
- Build must keep `_cygtls` layout compatible with stack padding and `_my_tls` access macros.
