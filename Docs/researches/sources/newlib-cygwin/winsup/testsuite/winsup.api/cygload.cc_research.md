# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/cygload.cc

## Purpose
This C++ test demonstrates and verifies dynamically loading `cygwin1.dll` from a Windows-native/MinGW process. It checks stack padding for Cygwin TLS, DLL initialization, symbol lookup, path conversion, errno handling, and signal delivery.

## Important APIs and Data Structures
- Implements `windows_error`, `cygwin::padding`, `cygwin::connector`, and `cygwin::error` declared in `cygload.h`.
- `cygloadCRTStartup()` creates `cygwin::padding` before jumping to `mainCRTStartup`.
- `connector` stores `HMODULE`, function pointers for `__errno`, `strerror`, path conversion routines, a signal thread handle, a critical section, and a map of signal callbacks.
- Test handlers include `hangup`, `interrupt`, and `catch_signal`.

## Control Flow
The custom startup allocates padding and backs up stack bytes near the stack base. `main` parses `-v`, `-testinterrupts`, and `-cygwin`. Inside a try block it constructs `cygwin::connector`, which loads the DLL, calls `cygwin_dll_init`, resolves core symbols, and spawns a signal-waiting thread. The test checks `strerror(ENOENT)`, converts `/usr` to a Windows path and stats it, stats a Windows system path through Cygwin's `stat`, verifies that opening a known nonexistent path yields `ENOENT`, registers signal handlers, raises `SIGUSR1`, and expects the handler to set `caught`. Destruction wakes the signal thread with `SIGUSR2`, closes the thread handle, and frees the DLL.

## Dependencies
- `cygload.h`, Windows API headers, C++ standard library, and MinGW runtime.
- Cygwin DLL exports: `cygwin_dll_init`, `__errno`, `strerror`, path conversion functions, `sigemptyset`, `sigaddset`, `sigwait`, `raise`, `open`, and `stat`.
- Built by the MinGW makefile with custom entry point `cygloadCRTStartup`.

## Integration Points
This test is wired into `testsuite/mingw/Makefile.am` as `cygload`. It validates the boundary between Windows-native processes and dynamically initialized Cygwin runtime behavior.

## Risks
- Stack-base assembly is architecture-specific and only supports configured cases.
- The connector destructor closes the Windows thread handle but does not actually use the resolved `pthread_join`; signal-thread shutdown relies on timing and `SIGUSR2`.
- Path conversion uses fixed `MAX_PATH` buffers.
- The exact `strerror(ENOENT)` English text is locale/runtime-sensitive.

## Test/Build Signals
- Normal successful execution is silent unless `-v` is passed and returns `0` only if `SIGUSR1` was caught.
- Distinct nonzero return codes identify failures in strerror, path conversion, Cygwin stat, errno, or signal receipt.
