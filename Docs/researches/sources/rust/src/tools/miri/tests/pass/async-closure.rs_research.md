# Research: sources/rust/src/tools/miri/tests/pass/async-closure.rs

## Purpose
Covers async closure trait calls via `AsyncFn`, `AsyncFnMut`, `AsyncFnOnce`, and normal closure comparisons.

## Important APIs/Data Structures
- Entry points and helpers: `block_on`, `call`, `call_mut`, `call_once`, `call_normal`, `call_normal_mut`, `main`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `std/core::future::Future`, `std/core::ops::`, `std/core::pin::pin`, `std/core::task::`.

## Control Flow
`main` drives the scenario by invoking `block_on`, `call`, `call_mut`, `call_once`, `call_normal`, `call_normal_mut`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: none in the file; it runs under the default Miri test configuration for its directory.
- Source dependencies include imports `std::future::Future`, `std::ops::{AsyncFn, AsyncFnMut, AsyncFnOnce}`, `std::pin::pin`, `std::task::*`.

## Integration Points
- This is a Miri pass regression test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- The risk is trait dispatch or state-machine lowering diverging between call modes.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
