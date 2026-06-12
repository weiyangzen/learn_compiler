# Research: sources/rust/library/std/src/sys/random/unix_legacy.rs

## Purpose
Provides random bytes for legacy Unix targets by reading `/dev/urandom`.

## Important APIs and Data Structures
Exports `fill_bytes`; uses a cached `OnceLock<File>` named `DEVICE`.

## Control Flow
Opens `/dev/urandom` on first use, then reads exactly the requested bytes into the destination. Any failure panics.

## Dependencies
Uses `File`, `Read`, and `OnceLock`.

## Integration Points
Selected by `random/mod.rs` for AIX, Hurd, L4Re, and QNX Neutrino.

## Risks
Assumes `/dev/urandom` exists and remains readable. It lacks Linux's explicit readiness polling.

## Test and Build Signals
No local tests; target runtime tests validate device availability.
