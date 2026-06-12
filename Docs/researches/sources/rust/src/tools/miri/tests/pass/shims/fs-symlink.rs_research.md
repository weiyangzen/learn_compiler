# Research: sources/rust/src/tools/miri/tests/pass/shims/fs-symlink.rs

## Purpose
Exercises Miri filesystem shims and their isolation or permission behavior through standard-library file APIs. The source is 50 line(s) long and contains 5 assertion site(s), 0 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `check_metadata`, `main`. The notable runtime/API surface is file handles; filesystem operations; Windows-specific APIs. Important call sites or helper names include `check_metadata`, `metadata`, `is_file`, `len`, `Ok`, `prepare_with_content`, `prepare`, `symlink`, `unwrap`, `symlink_file`, `open`, `new`, `read_to_end`, `as_slice`, `link`, `symlink_metadata`, `file_type`, `is_symlink`, and 2 more; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 5 assertion site(s) encode the expected result. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::fs::{File, read_link, remove_file}`, `std::io::{Read, Result}`, `std::path::Path`. attributes: `path = "../../utils/mod.rs"`, `cfg(unix)`, `cfg(windows)`. test directives: `ignore-host: windows # creating symlinks requires admin permissions on Windows`, `ignore-target: windows # File handling is not implemented yet`, `compile-flags: -Zmiri-disable-isolation`. runtime/library surface: standard library; conditional compilation; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
host-facing shims are sensitive to isolation flags, forwarded environment, paths, and platform differences. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
