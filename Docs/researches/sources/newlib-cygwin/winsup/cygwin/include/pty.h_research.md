# Research: sources/newlib-cygwin/winsup/cygwin/include/pty.h

## Purpose
Declares pseudo-terminal allocation helpers `openpty` and `forkpty`.

## Important APIs/Data Structures
Important declarations include functions `openpty`, `forkpty`; structs none declared; typedefs none declared; and macros/constants `__PTY_H__`. The header role is public C/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider.

## Control Flow
At compile time, the include path enters through the `__PTY_H__` guard; then imports `_ansi.h`, `sys/termios.h` before exposing local declarations; conditional blocks gate declarations on `__PTY_H__`, `__cplusplus`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `_ansi.h`, `sys/termios.h`.

## Integration Points
Integrates process, terminal, login-accounting, signal, debugger, and wait-status consumers with Cygwin's Unix-on-Windows ABI.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; preprocessor tests should confirm important constants remain available with expected values.
