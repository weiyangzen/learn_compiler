# Research: sources/rustup/src/test.rs

## Purpose

This public test support module provides helpers and fixtures for rustup integration/unit tests: environment mutation traits, temporary rustup/dist directories, host tuple helpers, CLI test exports, mock dist builders, topical-doc fixtures, hashing utilities, and common cross-architecture constants.

## Important APIs and Data Structures

`Env` abstracts setting environment variables on `Command` and `HashMap<String, String>`. Directory helpers include `test_dir`, `const_dist_dir`, `test_dist_dir`, and internal `tempdir_in_with_prefix`. `RustupHome` owns an isolated rustup home path with `apply`, `has`, `join`, `new_in`, and `remove`. `this_host_tuple` computes a test host triple. The `for_host!` macro formats strings with that host tuple. `topical_doc_data` exposes topic/path fixtures. `calc_hash` and `create_hash` compute SHA-256 hashes.

## Control Flow

Temporary directories are created near the test binary output tree to keep test artifacts grouped. `RustupHome::new_in` creates a persistent temp directory under a parent tempdir; `with_rustup_home` creates one, runs a closure, and removes it afterward. `this_host_tuple` uses `TargetTuple::from_host` through `TestProcess` on Windows and compile-time cfg mapping on Unix-like targets.

## Dependencies

It depends on rustup test submodules `clitools`, `dist`, and `mock`; `TargetTuple`; `TestProcess`; `sha2`; `tempfile`; `remove_dir_all`; and standard filesystem/process/env APIs.

## Integration Points

Integration tests import this module to construct isolated rustup homes, mock distribution servers, CLI contexts, and expected topical documentation paths. Windows tests re-export registry helpers from self-update code.

## Risks

Host tuple mapping is manually maintained for non-Windows targets and can lag new architectures/OSes. Persistent tempdirs require explicit cleanup. Environment key/value conversion unwraps Unicode conversion. Some helpers are only available under `#[cfg(test)]`.

## Test/Build Signals

The file itself is support code, not a test suite. Its correctness is signaled by downstream tests that create mock distributions, run CLI scenarios, and validate documentation topic resolution.
