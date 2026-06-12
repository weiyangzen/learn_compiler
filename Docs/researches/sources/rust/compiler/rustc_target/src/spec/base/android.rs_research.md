# Research: sources/rust/compiler/rustc_target/src/spec/base/android.rs

## Purpose
Adapts Linux target options for Android.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. It modifies Linux base fields: `os: Android`, `is_like_android`, DWARF v2, emulated TLS, disabled native thread-local, address sanitizer support, and respected CRT static setting.

## Control Flow
`opts` starts from `base::linux::opts()`, mutates Android-specific fields, and returns the result.

## Dependencies
Depends on Linux base options plus `Os`, `TlsModel`, and `SanitizerSet`.

## Integration Points
Used by Android target specs to inherit Linux defaults while matching Bionic/Android TLS and sanitizer constraints.

## Risks
TLS and DWARF choices affect runtime behavior and debugging. Sanitizer support is conservative and should track Android platform support.

## Test/Build Signals
Android target compile/link tests, sanitizer availability checks, TLS behavior tests, and debugger metadata checks are relevant.
