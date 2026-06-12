# Research: sources/rust/compiler/rustc_target/src/spec/base/managarm_mlibc.rs

## Purpose
Defines common options for Managarm with mlibc.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with `os: Managarm`, `env: Mlibc`, dynamic linking, executables, Unix family, rpath, PIE, full RELRO, TLS, and respected CRT static mode.

## Control Flow
Returns a single target options literal.

## Dependencies
Uses OS/env, RELRO, target options, and `cvs!`.

## Integration Points
Concrete Managarm targets use these libc and linker defaults.

## Risks
TLS, CRT-static, and PIE settings must track Managarm/mlibc loader support.

## Test/Build Signals
Managarm target build/link smoke tests, TLS checks, and CRT-static option tests are relevant.
