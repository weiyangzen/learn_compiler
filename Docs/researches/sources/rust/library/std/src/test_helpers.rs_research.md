# Research: sources/rust/library/std/src/test_helpers.rs

## Purpose
This file provides small std-internal helpers for tests: deterministic-ish random number generation that does not require `getrandom`, and temporary directory creation/removal.

## Important APIs/Data Structures
`test_rng()` returns `rand_xorshift::XorShiftRng` seeded from the caller location and `RandomState`. `TempDir(PathBuf)` wraps a temporary directory path. `tmpdir()` creates a fresh temporary directory and returns `TempDir`.

## Control Flow
`test_rng()` hashes `Location::caller()`, builds a 16-byte seed, and initializes `XorShiftRng`. `tmpdir()` chooses `env::temp_dir()`, appends a `rust-<random>` name, creates the directory, and returns a guard. `TempDir::drop()` removes the directory unless the thread is already panicking.

## Dependencies
It depends on `rand`, `rand_xorshift`, `RandomState`, `Location`, `Path`, `PathBuf`, `env`, `fs`, and `thread::panicking`.

## Integration Points
Std unit tests can call `tmpdir()` and `test_rng()` without requiring target OS randomness support. `TempDir` uses std filesystem APIs, so it is most suitable for tests where filesystem support is available.

## Risks
Random directory names can still collide because creation does not retry. Cleanup errors are unwrapped outside panics, so tests fail loudly on removal problems. The RNG is not cryptographically secure and is intentionally test-only.

## Test/Build Signals
These helpers are validated indirectly by tests that use them. Build signals include tier-3 targets without `getrandom`, where the replacement RNG avoids unsupported randomness APIs.
