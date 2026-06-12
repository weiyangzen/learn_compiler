# Research: sources/rust/library/std/tests/common/mod.rs

## Purpose
This helper module provides shared utilities for std integration tests: randomized test RNG seeding and temporary directory management with automatic cleanup.

## Important APIs/Data Structures
`test_rng()` returns a `rand_xorshift::XorShiftRng` seeded from a hash of the caller location plus fixed bytes, making seeds differ by call site. `TempDir(PathBuf)` wraps a temporary directory path and exposes `join` and `path`. `tmpdir()` creates a unique directory under `env::temp_dir()`.

## Control Flow
`tmpdir()` obtains the system temp directory, creates a seeded RNG, generates a `rust-<u32>` path, creates the directory, and returns `TempDir`. On drop, `TempDir` calls `fs::remove_dir_all`; it suppresses cleanup panic while another panic is already unwinding to avoid aborting the test process.

## Dependencies
The module uses `std::{env, fs, thread}`, `std::path::{Path, PathBuf}`, `rand::RngCore`, `rand::SeedableRng`, and `rand_xorshift`. It also uses `std::hash::RandomState` in the RNG seed path.

## Integration Points
Many std tests import `common::tmpdir` for isolated filesystem work and `common::test_rng` for randomized environment variable names. Its drop behavior is important for tests that mutate CWD or create files.

## Risks
The generated temp directory name can theoretically collide because it uses one `u32`; callers assume `create_dir` failure is exceptional. Cleanup may fail if the current directory remains inside the temp tree or if platform filesystem semantics retain handles. The RNG seed depends on caller location, so moving code changes generated names.

## Test/Build Signals
There are no direct tests in this file. Signals come from dependent tests successfully creating and cleaning temp directories without cross-test interference.
