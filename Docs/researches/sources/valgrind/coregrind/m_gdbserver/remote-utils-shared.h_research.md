# Research: sources/valgrind/coregrind/m_gdbserver/remote-utils-shared.h

## Purpose

`remote-utils-shared.h` declares small hex conversion helpers shared between Valgrind's embedded gdbserver and the standalone `vgdb` side.

## Important APIs/Data Structures

- `tohex(int nib)` converts a low nibble to an ASCII hex digit.
- `hexify(char *hex, const char *bin, int count)` converts binary bytes or a NUL-terminated string to lowercase hex.

## Control Flow

The header only declares functions. Implementations are included either directly for `vgdb`-style libc builds or through the embedded gdbserver wrapper that maps libc names to Valgrind core functions.

## Dependencies

The declarations are self-contained. The implementation depends on `strlen`, which is either libc `strlen` or a macro-mapped Valgrind implementation depending on inclusion path.

## Integration Points

`remote-utils.c`, `server.c`, and query/monitor handlers use `hexify` to encode monitor output, thread extra-info, executable names, command arguments, and remote protocol fields. The standalone `vgdb` code shares the same conversion behavior.

## Risks

Callers must provide buffers large enough for `2 * count + 1` bytes. `count == 0` means string mode in the implementation, so binary data containing NUL bytes must pass an explicit nonzero length.

## Test/Build Signals

Build signals include successful inclusion in both embedded and standalone contexts. Runtime signals include lowercase hex output matching GDB remote protocol expectations and correct handling of explicit binary lengths.
