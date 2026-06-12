# Research: sources/rust/compiler/rustc_target/src/spec/base/hurd.rs

## Purpose
Defines common GNU Hurd target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with Hurd OS, dynamic linking, Unix family, rpath, PIE, full RELRO, TLS, and respected CRT static mode.

## Control Flow
Returns a single `TargetOptions` literal.

## Dependencies
Uses OS, RELRO, target options, and `cvs!`.

## Integration Points
Base for Hurd target variants, including the GNU environment wrapper.

## Risks
CRT-static and TLS assumptions must match Hurd libc/toolchain support.

## Test/Build Signals
Hurd build/link smoke tests, TLS checks, and CRT-static option tests are useful.
