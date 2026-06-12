# Research: sources/rust/src/etc/rust-lldb

## Purpose
This wrapper starts LLDB with Rust-specific command and Python pretty-printer support. It selects the bundled LLDB when available and otherwise falls back to a system LLDB.

## Important APIs/data structures
The script asks `rustc` for the host tuple and sysroot, then constructs `RUST_LLDB="$RUSTC_SYSROOT/lib/rustlib/$host/bin/lldb"`. It imports `lldb_lookup.py` through `command script import` and sources `lldb_commands` before loading the target file.

## Control flow
It computes the bundled LLDB path and uses it if present. If not, it checks for `lldb` on `PATH`, emits a hard error when absent, and warns about LLDB 3.5.0 because of known Rust local-variable display issues. It then `exec`s LLDB with `--one-line-before-file` for the Python import and `--source-before-file` for command registration.

## Dependencies
The script depends on POSIX shell, `rustc`, LLDB, and sysroot files `lib/rustlib/etc/lldb_lookup.py` and `lib/rustlib/etc/lldb_commands`. The imported Python code depends on the LLDB Python module.

## Integration points
Installed toolchains expose this as `rust-lldb`. It is the launcher that wires `lldb_lookup.py`, `lldb_providers.py`, and `rust_types.py` into an LLDB session.

## Risks
The script calls `rustc` from `PATH` instead of preferring a colocated `rustc`, so an unexpected `PATH` can pair the wrapper with a different toolchain. The version check parses `lldb --version` with a simple field split, which may miss vendor-specific formats. If the sysroot support files move, startup succeeds only until LLDB tries to import or source missing files.

## Test/build signals
Functional validation is `rust-lldb <rust-binary>` followed by inspection of Rust structs, enums, strings, vectors, and maps. A fallback-path test should hide the bundled LLDB and verify either system LLDB use or a clear missing-LLDB error.
