# Research: sources/rust/library/std/src/sys/random/espidf.rs

## Purpose
Provides random bytes on ESP-IDF targets.

## Important APIs and Data Structures
Exports `fill_bytes(&mut [u8])` and declares external `esp_fill_random`.

## Control Flow
`fill_bytes` delegates the entire destination slice to `esp_fill_random`.

## Dependencies
Depends on ESP-IDF's C API and `c_void`.

## Integration Points
Selected by `random/mod.rs` for `target_os = "espidf"`.

## Risks
The external function has no Rust-visible error channel, so the backend assumes success.

## Test and Build Signals
Build and target runtime tests are the only direct signals.
