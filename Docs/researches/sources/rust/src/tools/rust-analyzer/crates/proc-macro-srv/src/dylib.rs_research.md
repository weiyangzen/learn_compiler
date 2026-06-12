# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/src/dylib.rs

## Purpose

Loads proc-macro dynamic libraries, verifies rustc ABI compatibility, finds the registrar symbol, keeps the library alive, and exposes macro listing/expansion through an `Expander`.

## Important APIs and Data Structures

Important types and functions are `Expander`, `LoadProcMacroDylibError`, `ProcMacroLibrary`, `Expander::new`, `Expander::expand`, `Expander::list_macros`, `ProcMacroLibrary::open`, `find_registrar_symbol`, `ensure_file_with_lock_free_access`, and platform-specific `load_library`.

## Control Flow

`Expander::new` canonicalizes the dylib, records its modified time, copies it on Windows to avoid locking, opens the library, and wraps it. Opening memory-maps the file, parses it with `object`, reads `.rustc` version info, rejects ABI mismatches, finds `_rustc_proc_macro_decls_`, loads the library with platform flags, and retrieves the static `ProcMacros` table.

## Dependencies

Depends on `libloading`, `object`, `memmap2`, `temp_dir`, `paths`, `libc` on Unix, local `dylib::version`, `dylib::proc_macros`, and proc-macro bridge/server traits.

## Integration Points

`ProcMacroSrv` caches `Expander` instances and calls this module for both macro discovery and expansion. CLI and client flows depend on its error strings for invalid path and ABI mismatch reporting.

## Risks

Unsafe dynamic loading is unavoidable and guarded by symbol/version validation, but remains ABI-sensitive. Strict version-string equality can reject otherwise usable dylibs. Windows copy behavior changes file paths and cleanup expectations; Unix `RTLD_DEEPBIND` differs across target environments.

## Test and Build Signals

Covered by macro listing/expansion tests and `dylib/version.rs` ABI test. Useful signals are invalid dylib path errors, ABI mismatch errors, and successful loading of `proc-macro-test`.
