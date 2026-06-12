# Research: sources/valgrind/coregrind/m_gdbserver/remote-utils-shared.c

## Purpose

`remote-utils-shared.c` implements hex encoding shared by the embedded gdbserver and `vgdb`. It avoids duplicate protocol conversion code across the two sides of the Valgrind/GDB bridge.

## Important APIs/Data Structures

- `tohex` returns `'0'` through `'9'` or `'a'` through `'f'` for nibble values.
- `hexify` writes two hex characters per input byte, appends a NUL terminator, and returns the number of input bytes converted.

## Control Flow

`hexify` treats `count == 0` as string mode and computes the input length with `strlen`. It then loops over input bytes, emits the high and low nibble through `tohex`, and terminates the output buffer.

## Dependencies

- Includes `remote-utils-shared.h`.
- Uses `strlen` from libc unless the embedding wrapper has already macro-mapped it to Valgrind's `VG_(strlen)`.

## Integration Points

The embedded gdbserver includes this file through `remote-utils-shared-gdbserver.c`, while other Valgrind utilities can compile it with normal libc. It supports remote monitor `O` packets, query responses, thread info strings, and register/memory hex payloads.

## Risks

The helper does no output bounds checking. Callers must allocate the exact maximum output size. String mode is unsafe for arbitrary binary data with zero bytes; those callers must pass an explicit count.

## Test/Build Signals

Runtime signals include correct hex encoding for monitor strings, path strings, and binary buffers. Build signals include no dependency on Valgrind core headers when used by standalone tools.
