# Research: sources/rust/library/std/src/sys/os_str/mod.rs

## Purpose
Selects the platform-specific `OsString`/`OsStr` storage backend.

## Important APIs/Data Structures
Re-exports `Buf` and `Slice` from one of three modules: `wtf8` for Windows and UEFI, `utf8` for Motor, and `bytes` for all other targets. The module forbids unsafe operations inside unsafe functions.

## Control Flow
Compile-time `cfg_select!` chooses a backend. No runtime dispatch exists.

## Dependencies
Depends on sibling modules `bytes`, `utf8`, and `wtf8`.

## Integration Points
This is the single backend-selection point for `crate::ffi::OsString` and `OsStr` internals. Higher layers rely on the selected `Buf`/`Slice` exposing a common API.

## Risks
Target selection determines encoding invariants. A target incorrectly routed to `bytes`, `utf8`, or `wtf8` will expose wrong raw-byte boundary and conversion behavior. Backend API drift causes compile failures here or in higher-level ffi modules.

## Test/Build Signals
Build all supported targets to ensure the cfg matrix selects a valid backend. OS string tests should cover byte, UTF-8, and WTF-8 configurations separately.
