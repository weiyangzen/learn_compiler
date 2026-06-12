# Research: sources/rust/library/std/src/sys/random/mod.rs

## Purpose
Routes random-byte generation to the correct target-specific backend and provides a default HashMap key generator for targets that do not override it.

## Important APIs and Data Structures
Re-exports `fill_bytes` from the selected backend. Re-exports backend-specific `hashmap_random_keys` for Linux/Android, WASI p2/p3, and unsupported targets; otherwise defines a default `hashmap_random_keys`.

## Control Flow
`cfg_select!` chooses among Linux, Windows, Apple, arc4random platforms, getentropy, ESP-IDF, Fuchsia, Hermit, getrandom, Unix legacy, Redox, Motor, SGX, Solid, TeeOS, Trusty, UEFI, VxWorks, WASI, zkVM, unsupported wasm/Xous/Vexos, or no backend. The fallback HashMap generator fills 16 bytes and converts them to two native-endian `u64`s.

## Dependencies
Depends on all platform modules via cfg selection and on `fill_bytes` for the fallback key path.

## Integration Points
This is the central `sys::random` interface used by higher-level standard library randomness consumers.

## Risks
Incorrect cfg routing can silently choose weaker, missing, or unsupported randomness. Some targets intentionally provide only panic or address-based fallback behavior.

## Test and Build Signals
Target matrix builds are the main signal. Runtime tests should confirm `fill_bytes` succeeds and HashMap keys are not constant on supported targets.
