# Research: sources/rust/compiler/rustc_session/src/search_paths.rs

## Purpose
This file models and indexes filesystem search paths used by the compiler for crates, native libraries, framework paths, dependencies, and sysroot libraries. Its main performance goal is efficient filename prefix/suffix lookup during repeated library searches.

## Important APIs/Data Structures
`SearchPath` stores a `PathKind`, directory path, and `FilesIndex`. `FilesIndex` wraps sorted `SearchPathFile` entries and supports `query(prefix, suffix)` plus `retain(prefixes)`. `SearchPathFile` stores only the UTF-8 filename as `Arc<str>` and reconstructs a full path with `path(dir)`. `PathKind` enumerates `Native`, `Crate`, `Dependency`, `Framework`, and `All`.

## Control Flow
`SearchPath::from_cli_opt` parses `-L` prefixes such as `native=`, `crate=`, `dependency=`, `framework=`, and `all=`, with unprefixed paths treated as `All`. Paths beginning with `@RUSTC_BUILTIN` are accepted only when unstable options are enabled and are resolved inside the target sysroot lib `builtin` directory. Empty paths are early-fatal errors.

`SearchPath::new` reads a directory, skips entries with non-UTF-8 filenames or read errors, stores filenames, sorts them, and builds `FilesIndex`. `FilesIndex::query` uses `partition_point` over sorted filenames to narrow to the requested prefix, then filters by suffix and returns the middle portion as the library stem.

## Dependencies
The file depends on `EarlyDiagCtxt`, `make_target_lib_path`, `TargetTuple`, `rustc_macros` encoding/hash derives, `PathBuf`, and `Arc`.

## Integration Points
`filesearch.rs` constructs `FileSearch` from `SearchPath` values and further refines their `FilesIndex`. Option parsing stores CLI search paths in `Options.search_paths`. Session construction creates sysroot search paths through `from_sysroot_and_triple`.

## Risks
Directory read failures silently produce an empty index, so missing paths surface later as unresolved libraries rather than immediate errors. Non-UTF-8 filenames are skipped by design because rustc output names are UTF-8. `query` relies on the sorted invariant established by `SearchPath::new`; constructing `FilesIndex` another way would break prefix partitioning.

## Test/Build Signals
There are no direct tests here. Useful signals are crate resolution tests, native library lookup tests, and command-line `-L` behavior including unstable `@RUSTC_BUILTIN` gating.
