# Research: sources/rust/src/tools/miri/tests/pass/align_strange_enum_discriminant_offset.rs

## Purpose
Covers an enum layout with an unusual discriminant offset to ensure construction and matching stay valid under Miri.

## Important APIs/Data Structures
- Entry points and helpers: `main`.
- Local data structures: `DeviceInfo`, `DeviceKind`.
- Important called APIs: assertions and language/runtime operations only.

## Control Flow
`main` drives the scenario by invoking `is_some`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: none in the file; it runs under the default Miri test configuration for its directory.
- The file is mostly self-contained and relies on the Rust standard/core library plus APIs referenced directly in expressions.

## Integration Points
- This is a Miri pass regression test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- Layout-sensitive enum changes could shift discriminant placement and expose interpreter assumptions.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
