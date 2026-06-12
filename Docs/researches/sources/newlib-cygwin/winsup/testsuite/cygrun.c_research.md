# Research: sources/newlib-cygwin/winsup/testsuite/cygrun.c

## Purpose
Native Windows testsuite launcher that starts test programs without using the installed Cygwin API, so tests exercise the just-built DLL.

## Important APIs/data structures
Implements `main` using `STARTUPINFO`, `PROCESS_INFORMATION`, `CreateProcess`, `WaitForSingleObject`, `GetExitCodeProcess`, `GetProcessId`, `SetEnvironmentVariable`, and timeout cleanup via `taskkill`.

## Control flow
Parses optional `-notimeout`, rejects missing or excess arguments, sets `CYGWIN_TESTING=1`, starts one command string, waits for completion or timeout, kills the process tree on timeout, normalizes large exit codes, closes handles, and returns the child status.

## Dependencies
Depends on native Windows headers and libraries rather than Cygwin runtime APIs.

## Integration points
Invoked by `cygrun.sh` as the backend launcher for Automake tests and for `mingw/cygload`.

## Risks
Command quoting is delegated to the caller, timeout cleanup depends on `taskkill`, and exit-code shifting can obscure unusual native statuses.

## Test/build signals
Build signal is native/mingw compilation; runtime timeout status is 124 and normal signal is successful test launching through `cygrun.sh`.
