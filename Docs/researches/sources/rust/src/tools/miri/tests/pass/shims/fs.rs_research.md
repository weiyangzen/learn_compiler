# Research: sources/rust/src/tools/miri/tests/pass/shims/fs.rs

## Purpose
Exercises Miri filesystem shims and their isolation or permission behavior through standard-library file APIs. The source is 514 line(s) long and contains 49 assertion site(s), 0 unsafe marker(s), 5 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`, `test_path_conversion`, `test_file`, `test_file_partial_reads_writes`, `test_file_clone`, `test_file_create_new`, `test_seek`, `check_metadata`, `test_metadata`, `test_file_set_len`, and 10 more. The notable runtime/API surface is vector allocation; file handles; filesystem operations; environment operations; Unix-specific APIs; Windows-specific APIs. Important call sites or helper names include `feature`, `cfg_attr`, `test_path_conversion`, `test_file`, `not`, `test_file_partial_reads_writes`, `test_file_create_new`, `test_metadata`, `test_seek`, `test_errors`, `test_from_raw_os_error`, `test_file_clone`, `test_file_set_len`, `test_file_sync`, `test_rename`, `test_directory`, `test_canonicalize`, `test_pread_pwrite`, and 80 more; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 49 assertion site(s) encode the expected result; 5 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::collections::BTreeMap`, `std::ffi::OsString`, `std::fs::{ self, File, OpenOptions, create_dir, read_dir, remove_dir, remove_dir_all, remove_file, rename, }`, `std::io::{ Error, ErrorKind, IoSlice, IoSliceMut, IsTerminal, Read, Result, Seek, SeekFrom, Write, }`, `std::path::Path`, `utils::check_nondet`. attributes: `feature(io_error_more)`, `feature(io_error_uncategorized)`, `cfg_attr(unix, feature(unix_file_vectored_at))`, `path = "../../utils/mod.rs"`, `cfg(unix)`, `cfg(not(any(target_os = "solaris", target_os = "android")))`, `cfg(all(unix, not(any(target_os = "solaris", target_os = "android"))))`. test directives: `compile-flags: -Zmiri-disable-isolation`. runtime/library surface: standard library; conditional compilation; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
host-facing shims are sensitive to isolation flags, forwarded environment, paths, and platform differences. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
