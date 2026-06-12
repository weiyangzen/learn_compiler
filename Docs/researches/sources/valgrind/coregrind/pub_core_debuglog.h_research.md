# Research: sources/valgrind/coregrind/pub_core_debuglog.h

## Purpose
Declares Valgrind's earliest, dependency-light debug logging facility and its standalone printf-style formatter.

## Important APIs/Data Structures
Exports `VG_(debugLog_startup)`, `VG_(debugLog_setXml)`, `VG_(debugLog_getLevel)`, `VG_(debugLog)`, and `VG_(debugLog_vprintf)`.

## Control Flow
Startup initializes a logging threshold. Later debug calls emit only when their level is enabled. `debugLog_vprintf` sends formatted bytes through a caller-provided sink.

## Dependencies
Includes standard `stdarg.h` and `pub_core_basics.h`; comments emphasize independence from other memory and libc facilities.

## Integration Points
Low-level modules can log during early startup, including address-space manager paths that cannot depend on richer output systems.

## Risks
Because this is early and low-level, adding dependencies can create startup cycles. Formatter changes can affect all debug output and XML escaping.

## Test/Build Signals
Build validates printf attributes. Runtime checks should cover log levels, XML escaping, formatting edge cases, and startup logging before normal allocation is ready.
