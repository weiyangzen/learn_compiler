# Research: sources/rust/src/tools/miri/tests/utils/fs.rs

## Purpose
This utility module provides filesystem helpers for Miri tests, including host-to-target path translation and temporary file preparation.

## Important APIs/data structures
Important APIs are `host_to_target_path`, `tmp`, `prepare`, `prepare_with_content`, `prepare_dir`, `OsString`, `PathBuf`, `fs`, `io`, and `miri_extern`. File-local definitions include `host_to_target_path`, `tmp`, `prepare`, `prepare_with_content`, `prepare_dir`.

## Control flow
Control flow is helper-oriented: tests call into `host_to_target_path`, `tmp`, `prepare`, `prepare_with_content`, `prepare_dir`, which perform small filesystem, IO, libc, Miri-extern, or nondeterminism operations and return results to the caller.

## Dependencies
Direct dependencies include `use std::ffi::OsString;`, `use std::path::PathBuf;`, `use std::{fs, io};`, `use super::miri_extern;`, `use std::ffi::{CStr, CString};`.

## Integration points
Integration point is Miri tests that import `tests/utils` directly or through `mod utils`; these helpers abstract unstable Miri externs and platform APIs.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build signal is the Miri pass-test harness: the program should compile and execute to completion with assertions intact.
