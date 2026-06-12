# Research: sources/rust/compiler/rustc_data_structures/src/flock/unsupported.rs

## Purpose

`flock/unsupported.rs` provides a fallback `Lock` implementation for targets without supported file locking.

## Important APIs/Data Structures

- `Lock(())` is a zero-sized placeholder.
- `Lock::new` always returns an `io::Error` with kind `Other` and message `file locks not supported on this platform`.
- `error_unsupported` always returns `true`.

## Control Flow

All constructor arguments are ignored. Callers receive an error immediately and can use `error_unsupported` to decide whether to degrade gracefully.

## Dependencies

It depends only on `std::io` and `std::path::Path`.

## Integration Points

Selected by `flock.rs` when no Linux, Unix, or Windows cfg matches.

## Risks

Any caller requiring mandatory locking must explicitly handle this unsupported result. Treating every error as unsupported is correct only for this backend because it never performs I/O.

## Test/Build Signals

Signals are builds for unsupported targets and tests asserting that construction fails and `error_unsupported` returns true.
