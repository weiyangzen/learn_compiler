# Research: sources/rust/src/etc/rust-gdb

## Purpose
This wrapper starts GDB with Rust pretty-printer support and source path remapping. It makes a normal `gdb` invocation aware of Rust's sysroot debugger support files.

## Important APIs/data structures
The script resolves `rustc`, computes `RUSTC_SYSROOT`, sets `GDB_PYTHON_MODULE_DIRECTORY`, extracts `RUSTC_COMMIT_HASH` from `rustc -vV`, and executes `${RUST_GDB:-gdb}`. It passes GDB `-iex` commands to add an auto-load safe path and substitute `/rustc/<commit>` paths to installed Rust sources.

## Control flow
It prefers a `rustc` binary located beside the script, otherwise uses `rustc` from `PATH`. It asks rustc for the sysroot, derives the pretty-printer directory, obtains the commit hash, extends `PYTHONPATH`, and `exec`s GDB with the Rust support directory and all user arguments.

## Dependencies
It depends on POSIX shell behavior, `rustc`, `sed`, GDB, the sysroot `lib/rustlib/etc` directory, and Python pretty-printer modules in that directory.

## Integration points
Installed Rust toolchains expose this script as `rust-gdb`. The GDB Python pretty printers are loaded via the support directory and GDB auto-load safe path. Source path substitution integrates debugger file locations with Rust source installed under `lib/rustlib/src/rust`.

## Risks
If `rustc -vV` output changes or lacks a commit hash, source remapping may be incomplete. The wrapper appends to `PYTHONPATH`; with `set -u`, an unset `PYTHONPATH` can be shell-dependent and may fail in strict shells. Custom `RUST_GDB` values are executed unquoted as a command expansion, which permits multiword commands but requires careful user input.

## Test/build signals
Smoke testing consists of running `rust-gdb --args <binary>` and confirming that Rust standard-library values use pretty printers and source paths resolve into the sysroot source tree. There is no standalone build step for this script.
