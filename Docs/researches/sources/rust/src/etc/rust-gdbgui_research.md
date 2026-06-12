# Research: sources/rust/src/etc/rust-gdbgui

## Purpose
This wrapper launches `gdbgui` with GDB configured for Rust pretty printers and source path remapping. It provides a browser-based debugging path equivalent to `rust-gdb`.

## Important APIs/data structures
The script supports help flags, resolves `rustc`, computes `RUSTC_SYSROOT`, `GDB_PYTHON_MODULE_DIRECTORY`, and `RUSTC_COMMIT_HASH`, and honors `RUST_GDB` and `RUST_GDBGUI` overrides. `GDB_ARGS` contains the GDB startup commands passed through `gdbgui --gdb-cmd`.

## Control flow
With no arguments or help flags, it prints usage and hints, then exits. Otherwise it resolves the Rust sysroot and commit hash, builds the GDB command string with pretty-printer support, extends `PYTHONPATH`, and `exec`s gdbgui with the user arguments.

## Dependencies
It depends on POSIX shell, `rustc`, `sed`, GDB, `gdbgui`, and the Rust sysroot's debugger helper directory. The browser UI behavior depends on gdbgui itself.

## Integration points
This script is an installed toolchain helper. It integrates Rust pretty printers into gdbgui by embedding the configured GDB command rather than by directly loading Python modules itself.

## Risks
The command string contains nested shell quoting, making paths with unusual characters a potential weak point. As with `rust-gdb`, commit-hash parsing controls source substitution quality. Users may need to adjust gdbgui startup behavior because Rust's generated `main` path does not always match gdbgui's default main-breakpoint assumption.

## Test/build signals
The help path can be tested without dependencies beyond the shell. Functional validation requires launching gdbgui on a Rust executable and confirming that pretty printers load, source paths resolve, and user-supplied program arguments survive the wrapper.
