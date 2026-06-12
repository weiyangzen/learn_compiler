# Research: sources/nasm/nasmlib/zerobuf.c

## Purpose
Defines a shared zero-filled buffer for efficient zero writes.

## Important APIs/Data Structures
Exports `const uint8_t zero_buffer[ZERO_BUF_SIZE]`. The C static initialization rules ensure all bytes are zero.

## Control Flow
No runtime control flow. The object contributes a read-only zero buffer at link time.

## Dependencies
Depends on `compiler.h` and `nasmlib.h` for `ZERO_BUF_SIZE` and integer types.

## Integration Points
Used by `fwritezero` and any code needing a reusable block of zeros without stack allocation.

## Risks
Changing `ZERO_BUF_SIZE` affects write chunking behavior and object size. The buffer must remain const and globally available.

## Test/Build Signals
Build/link tests catch missing definition. A simple memory test can verify all bytes are zero and the exported size matches `ZERO_BUF_SIZE`.
