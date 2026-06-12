# Research: sources/valgrind/coregrind/pub_core_demangle.h

## Purpose
Declares core demangling helpers for C++ names and Valgrind's Z-encoded redirection symbols.

## Important APIs/Data Structures
Exports `VG_(demangle)`, `VG_(maybe_Z_demangle)`, and global `VG_(lang_is_ada)`.

## Control Flow
Name consumers call `VG_(demangle)` with flags selecting C++ and/or Z demangling. Redirection parsing calls `maybe_Z_demangle` to split soname/function/wrap metadata.

## Dependencies
Includes `pub_core_basics.h`.

## Integration Points
Used by debuginfo name presentation, redirection/wrapping, and user-facing diagnostics that need readable symbols.

## Risks
Output pointers and buffer ownership are implementation-defined by the demangler. Incorrect Z parsing can break function replacement. `lang_is_ada` is global state set by symbol recognition.

## Test/Build Signals
Tests should cover C++ mangled names, Z-encoded wrappers, malformed Z strings, Ada-like symbols, and option-controlled demangling.
