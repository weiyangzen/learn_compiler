# Research: sources/rust/src/tools/miri/tests/pass/async-fn.rs

## Purpose
Validates async function execution across aggregates, never types, partial initialization, byte-reading futures, and a manual future runner.

## Important APIs/Data Structures
- Entry points and helpers: `foo`, `add`, `build_aggregate`, `never`, `includes_never`, `partial_init`, `read_exact`, `hello_world`, `uninhabited_variant`, `run_fut`, `main`.
- Local data structures: `Never`.
- Important called APIs: `std/core::future::Future`, `std/core::task::`.

## Control Flow
`main` drives the scenario by invoking `run_fut`, `foo`, `build_aggregate`, `includes_never`, `partial_init`, `hello_world`, `uninhabited_variant`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: none in the file; it runs under the default Miri test configuration for its directory.
- Source dependencies include imports `std::future::Future`.

## Integration Points
- This is a Miri pass regression test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- The key risks are generator state layout, uninhabited variants, and correct polling to completion.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
