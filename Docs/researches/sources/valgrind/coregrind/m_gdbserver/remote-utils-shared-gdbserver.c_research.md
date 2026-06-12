# Research: sources/valgrind/coregrind/m_gdbserver/remote-utils-shared-gdbserver.c

## Purpose

`remote-utils-shared-gdbserver.c` adapts the shared remote utility implementation for the embedded gdbserver build. It includes `server.h` first so libc-like calls used by the shared code resolve to Valgrind's core wrappers.

## Important APIs/Data Structures

- The file contributes the implementations of `tohex` and `hexify` by including `remote-utils-shared.c`.
- It has no independent data structures.

## Control Flow

There is no distinct control flow. The preprocessor includes `server.h`, then includes the shared C implementation into this translation unit.

## Dependencies

- `server.h` defines the Valgrind-compatible libc macro environment and common gdbserver types.
- `remote-utils-shared.c` contains the actual functions.

## Integration Points

This wrapper ensures embedded gdbserver code and standalone `vgdb` code use identical hex conversion semantics while still using the right runtime library environment. `server.c` and `remote-utils.c` consume the resulting functions through `remote-utils-shared.h` declarations.

## Risks

Including a `.c` file directly is fragile if the included implementation grows dependencies that are not safe in both contexts. Include order matters: `server.h` must remain before the shared implementation so macro mapping is active.

## Test/Build Signals

Build signals are successful compilation without duplicate definitions and correct symbol visibility for `tohex` and `hexify`. Runtime signals are the same as `remote-utils-shared.c`: protocol hex output matches the standalone side.
