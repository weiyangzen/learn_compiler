# Research: sources/rust/compiler/rustc_target/src/spec/base/linux.rs

## Purpose
Defines common Linux target options used by GNU, musl, uClibc, OHOS, and related Linux variants.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with dynamic linking, Unix family, rpath, PIE, full RELRO, TLS, respected CRT static mode, default unwind tables, and packed/unpacked/off split debuginfo support.

## Control Flow
Returns a `TargetOptions` literal.

## Dependencies
Uses `Cow`, OS, RELRO, split debuginfo, target options, and `cvs!`.

## Integration Points
Most Linux-like base modules build from this function and override only environment/runtime-specific fields.

## Risks
Changes propagate broadly across Linux targets. Default unwind tables affect binary size and backtrace behavior.

## Test/Build Signals
Linux target option snapshots, backtrace tests, split debuginfo tests, PIE/RELRO link checks, and CRT-static behavior are relevant.
