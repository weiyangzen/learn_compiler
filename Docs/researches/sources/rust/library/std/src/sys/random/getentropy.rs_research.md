# Research: sources/rust/library/std/src/sys/random/getentropy.rs

## Purpose
Implements random byte filling through POSIX `getentropy`, currently for targets such as Emscripten where other secure sources are unavailable or unsuitable.

## Important APIs and Data Structures
Exports `fill_bytes(&mut [u8])`.

## Control Flow
`fill_bytes` splits the destination into chunks of at most 256 bytes, calls `libc::getentropy` for each chunk, and asserts the call does not return `-1`.

## Dependencies
Depends on libc `getentropy`.

## Integration Points
Selected by `random/mod.rs` for `target_os = "emscripten"`.

## Risks
Large requests require chunking due to the API limit. Failure panics rather than returning `io::Result`.

## Test and Build Signals
No local tests; target builds and runtime random-source tests are relevant.
