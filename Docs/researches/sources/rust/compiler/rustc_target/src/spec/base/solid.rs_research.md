# Research: sources/rust/compiler/rustc_target/src/spec/base/solid.rs

## Purpose
Defines common SOLID ASP3 target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with SOLID ASP3 OS, `kmc` vendor, executables disabled, non-leaf frame pointers, and TLS enabled.

## Control Flow
Returns a small target options literal.

## Dependencies
Uses frame pointer, OS, and target options.

## Integration Points
Concrete SOLID targets inherit embedded/RTOS-oriented defaults.

## Risks
Executables-disabled behavior affects produced crate types; TLS support must match the target runtime.

## Test/Build Signals
SOLID target compile tests, crate-type restrictions, and TLS codegen checks are relevant.
