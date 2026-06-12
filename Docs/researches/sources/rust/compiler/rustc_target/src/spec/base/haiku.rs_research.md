# Research: sources/rust/compiler/rustc_target/src/spec/base/haiku.rs

## Purpose
Defines common Haiku target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with `os: Haiku`, dynamic linking, Unix family, and full RELRO.

## Control Flow
Returns a small `TargetOptions` literal.

## Dependencies
Uses OS, RELRO, target options, and `cvs!`.

## Integration Points
Concrete Haiku target specs inherit these OS and linker-security defaults.

## Risks
Minimal defaults rely on concrete targets or defaults for other linker behavior; missing fields can surface as platform-specific link failures.

## Test/Build Signals
Haiku target build/link smoke tests and dynamic linking checks are relevant.
