# Research: sources/rust/src/tools/miri/test-cargo-miri/proc-macro-crate/build.rs

## Purpose
This build script belongs to a cargo-miri fixture. It exercises host-side build script behavior before Miri runs target code, typically by setting environment variables, emitting Cargo directives, or touching dependency probe logic.

## Important APIs/Data Structures
Important entry points are `main`. Imports include `use std::env`. The meaningful data structure is the Cargo build-script output protocol on stdout.

## Control Flow
Cargo executes `main` on the host during package build. The script reads the host environment or computes fixture values, prints Cargo directives, and then target code observes the resulting cfg/env values during cargo-miri runs.

## Dependencies
Depends on Cargo build-script semantics and any imported standard-library modules or build dependencies used by the file. It is host code, not interpreted target code.

## Integration Points
Integrated by cargo-miri integration test runner; it verifies cargo-miri keeps host build scripts separate from Miri-interpreted target artifacts while still propagating expected metadata to the compiled crate.

## Risks
Changing emitted directives or environment-variable precedence can invalidate cargo-miri reference output. Build scripts can also accidentally introduce host-specific nondeterminism if they depend on paths, times, or ambient variables.

## Test/Build Signals
Signal comes from the surrounding cargo-miri test successfully building the package and from target tests/assertions that consume the build-script-provided values.
