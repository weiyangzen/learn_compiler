# Research: sources/rust/src/tools/miri/tests/pass-dep/num_cpus.rs

## Purpose
Checks the `num_cpus` crate integration under Miri with isolation disabled, asserting that CPU-count discovery succeeds.

## Important APIs/Data Structures
- Entry points and helpers: `main`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: assertions and language/runtime operations only.

## Control Flow
`main` drives the scenario by invoking `get`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@compile-flags: -Zmiri-disable-isolation`.
- Source dependencies include external crates/APIs `num_cpus`.

## Integration Points
- This is a Miri pass-dep crate integration test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- The value can be host-dependent, so the meaningful signal is successful nonzero discovery rather than a fixed count.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
