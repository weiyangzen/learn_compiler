# Research: sources/rust/library/std/src/sys/random/unsupported.rs

## Purpose
Provides behavior for targets without supported random data generation.

## Important APIs and Data Structures
Exports `fill_bytes` and `hashmap_random_keys`.

## Control Flow
`fill_bytes` always panics. `hashmap_random_keys` derives two `u64` values from stack and heap allocation addresses as a weak fallback.

## Dependencies
Uses pointer address extraction and `Box`.

## Integration Points
Selected by `random/mod.rs` for wasm unknown, Xous, and Vexos.

## Risks
HashMap keys are not cryptographically secure and may have low entropy. General random-byte requests are unsupported by design.

## Test and Build Signals
Builds should compile on unsupported targets; runtime users must avoid `fill_bytes` unless they expect a panic.
