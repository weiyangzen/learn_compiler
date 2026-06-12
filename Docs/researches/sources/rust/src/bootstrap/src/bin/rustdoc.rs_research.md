# Research: sources/rust/src/bootstrap/src/bin/rustdoc.rs

## Purpose
This binary is the rustdoc shim used by Cargo during bootstrap. It injects sysroot, dylib path, host flags, unstable flags, and rustc crate documentation attributes before invoking the real rustdoc.

## Important APIs/Data Structures
The main API is `main()`. It imports helper functions from `../utils/shared_helpers.rs`: `dylib_path`, `dylib_path_var`, `maybe_dump`, `parse_rustc_stage`, `parse_rustc_verbose`, and `parse_value_from_args`.

## Control Flow
The shim reads arguments and environment, locates `RUSTDOC_REAL`, `RUSTDOC_LIBDIR`, and `RUSTC_SYSROOT`, detects target builds, and prepends libdir to the dynamic library path. Target builds get `--sysroot` if missing; host builds get `RUSTC_HOST_FLAGS`. It applies `-Z force-unstable-if-unmarked` when requested, adds `--cfg=bootstrap` on stage0, adds rustdoc-specific crate attributes for `rustc_*` crates, optionally dumps and logs the command, then exits with rustdoc's status.

## Dependencies
It depends on environment variables set by bootstrap and on the shared helper module. It uses `std::process::Command`, path handling, and environment APIs.

## Integration Points
Cargo uses this shim as rustdoc in staged builds. It integrates rustdoc generation with bootstrap sysroots and ensures in-tree rustc documentation gets the Rust logo, nightly html root URL, and `rustdoc_internals` where appropriate.

## Risks
Missing environment variables cause hard failures. The stage0 `--cfg=bootstrap` behavior compensates for Cargo not passing rustdoc flags to proc macros, so removing it can cause unexpected cfg warnings or build failures. Crate-name based rustdoc attributes must avoid `rustc_proc_macro`.

## Test/Build Signals
Signals include successful `x.py doc`, rustc crate documentation generation, correct dylib lookup, command dumps under shim dump mode, and verbose command output when `RUSTC_VERBOSE` is high.
