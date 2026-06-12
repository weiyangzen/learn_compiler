# Research: sources/rust/compiler/rustc_target/src/spec/base/helenos.rs

## Purpose
Defines common HelenOS target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with dynamic linking, default libraries enabled, rpath, full RELRO, abort panics, and inline stack probes.

## Control Flow
Returns one `TargetOptions` literal.

## Dependencies
Uses OS, panic strategy, RELRO, stack probe type, and target options.

## Integration Points
Concrete HelenOS targets use these defaults to link with libgcc and platform libraries.

## Risks
The explicit `no_default_libraries: false` is important for libgcc retention. Stack probe and panic defaults affect runtime support requirements.

## Test/Build Signals
HelenOS link tests with default libraries, stack probe codegen, and panic-abort builds are relevant.
