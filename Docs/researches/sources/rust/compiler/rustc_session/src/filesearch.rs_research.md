# Research: sources/rust/compiler/rustc_session/src/filesearch.rs

## Purpose
This file implements library and tool search helpers for `rustc_session`. It wraps command-line and sysroot library search directories in `FileSearch`, filters each directory's indexed files down to library-like prefixes for the active target, and provides platform-specific discovery of the default sysroot.

## Important APIs/Data Structures
`FileSearch` stores `cli_search_paths: Vec<SearchPath>` and one target library path `tlib_path: SearchPath`. `cli_search_paths(kind)` returns only user-supplied paths matching a `PathKind`; `search_paths(kind)` chains matching CLI paths with the target lib path. `make_target_lib_path` and `make_target_bin_path` construct `$sysroot/lib/rustlib/$target/lib` and `$sysroot/lib/rustlib/$target/bin`.

`default_sysroot` is the major standalone API. It first tries to infer a sysroot from a symlinked `argv[0]`, then falls back to locating the current compiler driver dynamic library and walking upward.

## Control Flow
`FileSearch::new` clones the CLI paths and target lib path, then calls `refine` with prefixes `lib`, the target staticlib prefix, and the target DLL prefix. `refine` mutates each `SearchPath.files` index through `FilesIndex::retain`, leaving a smaller candidate set for later crate/native-library lookup.

`default_sysroot` has two discovery phases. `from_env_args_next` only accepts `argv[0]` when it is a symlink and the inferred rustlib directory exists. Otherwise `default_from_rustc_driver_dll` calls `current_dll_path`, removes directory layers from the discovered driver library path, handles target-lib and multiarch-lib layouts, and returns the candidate sysroot or panics with context.

`current_dll_path` has separate Unix, Windows, and WASI implementations. Unix uses `dladdr`, except AIX uses `loadquery` to find the shared object containing the function descriptor. Windows uses `GetModuleHandleExW` and `GetModuleFileNameW`, then canonicalizes and normalizes verbatim paths for GCC compatibility. WASI reports unsupported.

## Dependencies
This file depends on `SearchPath`, `PathKind`, `FilesIndex::retain`, `rustc_target::relative_target_rustlib_path`, target static/dynamic library naming fields, `rustc_fs_util::try_canonicalize`, standard filesystem/environment APIs, `libc` on Unix/AIX, and Win32 loader APIs on Windows.

## Integration Points
`Session::build_session` constructs target and host `FileSearch` values from parsed `Options.search_paths` and sysroot `SearchPath`s. Linker and crate loading code can ask `Session::target_filesearch()` or `host_filesearch()` for filtered search candidates. `default_sysroot` is part of early option/config setup before a full `Session` exists.

## Risks
Sysroot inference is platform-sensitive and path-layout-sensitive. The `argv[0]` branch intentionally preserves symlink semantics for content-addressable storage, so over-canonicalizing there would regress supported layouts. Dynamic-library discovery contains unsafe FFI and assumes the compiler driver is loaded from a known sysroot layout. `refine` is prefix-based, so incorrect target prefixes could hide valid libraries.

## Test/Build Signals
There are no local unit tests in this file. Build coverage comes from compiling on supported platforms and from downstream integration tests that need sysroot discovery, target library lookup, and linker tool lookup to work. Platform-specific branches require target/host CI or manual cross-platform checks.
