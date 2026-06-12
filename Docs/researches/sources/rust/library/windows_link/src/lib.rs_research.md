# Research: sources/rust/library/windows_link/src/lib.rs

## Purpose
This no-std/no-core crate provides the `link!` macro used by generated Windows bindings in std. It wraps `extern` blocks with appropriate `#[link]` attributes.

## Important APIs/Data Structures
The important APIs are the public macros `link_raw_dylib!`, `link_dylib!`, and feature-selected `link!`. `link_raw_dylib!` emits raw-dylib imports with `+verbatim`, and on x86 also uses `import_name_type = "undecorated"`. `link_dylib!` emits imports linked against `kernel32`.

## Control Flow
Macro expansion selects raw-dylib or import-library style based on the `windows_raw_dylib` feature. When raw-dylib is disabled and the target is not Cygwin, an empty extern block links additional import libraries: `ntdll`, `userenv`, `ws2_32`, `dbghelp`, and optionally `advapi32` for `target_vendor = "win7"`.

## Dependencies
The crate uses `#![no_std]`, `#![no_core]`, and unstable `decl_macro`/`no_core` features. It depends on rustc link attribute support and target cfgs.

## Integration Points
Generated Windows bindings call `windows_link::link!` to declare imported Windows APIs. Backtrace symbolization relies on `dbghelp`. The crate substitutes for the `windows-targets` style import-library model inside the Rust repository.

## Risks
The macro assumes extern blocks are not semantically tied to the library named in the same block when using the fallback kernel32 path. Linker behavior, x86 symbol decoration, and Cygwin exceptions are sensitive. Incorrect library lists can surface as unresolved symbols only on specific Windows configurations.

## Test/Build Signals
Important signals are Windows GNU/MSVC std builds, generated binding compile tests, and link-time resolution of APIs across the listed system libraries. `windows_raw_dylib` coverage is needed because it changes generated link attributes.
