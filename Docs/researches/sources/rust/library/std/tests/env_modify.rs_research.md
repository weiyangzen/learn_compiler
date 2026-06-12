# Research: sources/rust/library/std/tests/env_modify.rs

## Purpose
This separate integration test covers mutating process environment variables. It is isolated because environment changes are process-global and can break unrelated tests.

## Important APIs/Data Structures
`make_rand_name()` generates an unused random `OsString` variable name using `Alphanumeric` and `common::test_rng`. `eq` compares `Option<OsString>` against expected string values. The tests exercise unsafe `set_var`, unsafe `remove_var`, `var`, `var_os`, `vars_os`, and `home_dir`.

## Control Flow
Basic tests set, overwrite, remove, and read variables, including large values. `test_env_set_var` proves an existing `vars_os` iterator does not see later mutations while a new iterator does. `env_home_dir` preserves old variables, mutates `HOME` or `USERPROFILE` according to platform, checks `home_dir`, and restores values. The Miri-only multithreaded test repeatedly reads and writes `foo` to check Miri's race model.

## Dependencies
The file uses `std::env::*`, `std::ffi::{OsStr, OsString}`, `rand::distr`, `std::thread`, and `common::test_rng`. Platform behavior is selected with `cfg_select!` and cfg attributes.

## Integration Points
It integrates with OS environment storage, Rust's unsafe environment mutation API, iterator snapshot semantics, and platform-specific home directory lookup.

## Risks
Environment mutation is unsafe because concurrent access may be undefined or platform-sensitive. Random names can collide, although the test asserts absence first. `home_dir` semantics differ across Unix, Android, and Windows, and the test must restore user state to avoid contaminating later tests.

## Test/Build Signals
Assertions on `var_os`, `vars_os`, and `home_dir` are the runtime signals. Emscripten and non-Unix/non-Windows gates prevent unsupported cases from producing false failures.
