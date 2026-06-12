# Research: sources/valgrind/coregrind/pub_core_libcassert.h

## Purpose
Declares core assertion, panic, and low-level exit helpers.

## Important APIs/Data Structures
Defines `I_die_here`, `vg_assert`, and `vg_assert2`; exports `VG_(core_panic)`, `VG_(core_panic_at)`, `VG_(client_exit)`, `VG_(exit_now)`, and `VG_(unimplemented)`.

## Control Flow
Assertions call `VG_(assert_fail)` on failure. Panic/exit functions terminate Valgrind or the client-facing execution path, with `core_panic_at` accepting unwind registers for diagnostics.

## Dependencies
Includes `pub_tool_libcassert.h` and `pub_core_basics.h`.

## Integration Points
Used throughout core code for invariants, unimplemented paths, fatal errors, and clean low-dependency exits.

## Risks
Assertion macros embed file, line, and function metadata and assume core context. Misusing `client_exit` versus `exit_now` can skip required shutdown behavior.

## Test/Build Signals
Build checks printf/noreturn attributes. Fatal-path tests should validate assertion messages, panic backtraces, and exit status behavior.
