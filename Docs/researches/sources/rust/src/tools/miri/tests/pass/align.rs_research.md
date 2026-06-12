# Research: sources/rust/src/tools/miri/tests/pass/align.rs

## Purpose
Tests manual alignment arithmetic and slice `align_to` behavior under permissive provenance.

## Important APIs/Data Structures
- Entry points and helpers: `manual_alignment`, `align_to`, `main`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: assertions and language/runtime operations only.

## Control Flow
`main` drives the scenario by invoking `manual_alignment`, `align_to`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@compile-flags: -Zmiri-permissive-provenance`.
- The file is mostly self-contained and relies on the Rust standard/core library plus APIs referenced directly in expressions.

## Integration Points
- This is a Miri pass regression test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- Alignment checks must distinguish integer address manipulation from valid typed access; incorrect provenance handling can make the assertions misleading.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
