# Research: sources/rust/library/std/src/sys/random/fuchsia.rs

## Purpose
Uses the Fuchsia Zircon kernel CPRNG to fill random byte buffers.

## Important APIs and Data Structures
Exports `fill_bytes(&mut [u8])` and declares `zx_cprng_draw`.

## Control Flow
`fill_bytes` passes the slice pointer and length to `zx_cprng_draw`.

## Dependencies
Links against `zircon`.

## Integration Points
Selected by `random/mod.rs` for Fuchsia.

## Risks
The syscall is treated as infallible from this interface. Linkage to Zircon must be available.

## Test and Build Signals
No local tests; Fuchsia builds validate the binding.
