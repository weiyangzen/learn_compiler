# Research: sources/rust/src/tools/miri/tests/pass/async-closure-drop.rs

## Purpose
Checks drop behavior for values captured by async closures when driven by a simple executor.

## Important APIs/Data Structures
- Entry points and helpers: `block_on`, `call_once`, `main`.
- Local data structures: `DropMe`.
- Important called APIs: `std/core::future::Future`, `std/core::pin::pin`, `std/core::task::`.

## Control Flow
`main` drives the scenario by invoking `block_on`, `DropMe`, `call_once`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: none in the file; it runs under the default Miri test configuration for its directory.
- Source dependencies include imports `std::future::Future`, `std::pin::pin`, `std::task::*`.

## Integration Points
- This is a Miri pass regression test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- The file is sensitive to future state-machine drop order and whether captures are retained until completion.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
