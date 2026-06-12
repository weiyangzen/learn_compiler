# Research: sources/newlib-cygwin/winsup/cygwin/DevDocs/how-cygtls-works.txt

## Purpose
This developer note documents `_cygtls`, Cygwin's per-thread context stored near the base of each thread stack and reached through the Windows Thread Environment Block.

## Important APIs/Data Structures
Key structures and APIs include `_cygtls`, `__CYGTLS_PADSIZE__`, `NtCurrentTeb()->Tib.StackBase`, `_my_tls`, `_cygtls::init_thread`, `initialize_main_tls`, `_dll_crt0`, `dll_entry`, `munge_threadfunc`, `threadfunc_fe`, `_cygtls::call`, `call2`, `exception_list`, and `init_exceptions`.

## Control Flow
The main thread has stack space reserved by `_dll_crt0`, which passes it to `initialize_main_tls` and `_cygtls::init_thread`; it exits through `cygwin_exit` rather than returning so the storage lifetime is stable. Other threads are intercepted during `DLL_THREAD_ATTACH`: Cygwin replaces the thread entry path, allocates stack padding, initializes exceptions, initializes `_cygtls`, and exits through `ExitThread`.

## Dependencies
The mechanism depends on Windows TEB/TIB layout, stack-base tracking, Cygwin DLL entry code, exception setup, and architecture-specific access to thread-local context.

## Integration Points
Signal handling, exceptions, errno-like state, thread startup, and dynamically loaded Cygwin DLL initialization all depend on correct `_cygtls` setup.

## Risks
Dynamic loading from non-Cygwin applications is sensitive: callers must not use the bottom `__CYGTLS_PADSIZE__` bytes before `cygwin_dll_init`. Stack layout changes can corrupt `_cygtls` access. The padding is a reservation guarantee, not a simple direct object placement description.

## Test/Build Signals
Useful signals include main-thread startup, pthread/thread attach paths, exception handling, signal handling, `winsup/testsuite/cygload`, and GDB inspection with `info w32 tib`.
