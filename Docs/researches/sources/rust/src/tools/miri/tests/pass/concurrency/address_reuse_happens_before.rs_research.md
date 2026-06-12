# Research: sources/rust/src/tools/miri/tests/pass/concurrency/address_reuse_happens_before.rs

## Purpose
This file is a self-contained Miri pass test focused on address reuse happens before. Within the listed subset it contributes coverage for threading, synchronization, atomics, and Miri concurrency scheduling, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: Regression test for <https://github.com/rust-lang/miri/issues/3450>: When the address gets reused, there should be a happens-before relation. We try to get an allocation at the same address as the global `ADDR`. If we fail too often,

## Important APIs/Data Structures
- Public or local functions exercised: `addr`, `thread1`, `thread2`.
- Local data structures: structs none; enums none; traits none.
- Static/constant state: statics `ADDR`, `VAL`; consts none.
- Imported APIs: `use std::cell::SyncUnsafeCell`, `use std::sync::atomic::AtomicUsize`, `use std::sync::atomic::Ordering::Relaxed`, `use std::thread`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `thread::`, `spawn`, `Atomic`, `Ordering`, `Box`, `Cell`, `UnsafeCell`, `alloc`.

## Control Flow
`main` drives the test by invoking or constructing `spawn`, `join`, `unwrap`, `store`, `get`, `write`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions isolate the interesting operation from `main`, which makes failures easier to attribute to a specific semantic case.

## Dependencies
The source declares compile flags `//@compile-flags: -Zmiri-address-reuse-cross-thread-rate=1.0`; other directives `#![feature(sync_unsafe_cell)]`.
Runtime dependencies are standard threading APIs and Miri deterministic/preemption scheduling; `std::sync::atomic` memory-ordering primitives; standard allocation, collection, or allocator interfaces; interior mutability primitives. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `concurrency`, it also integrates with Miri scheduler and data-race detection behavior, so ordering assumptions in the test are part of the signal.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- the result can depend on deterministic scheduling assumptions and precise happens-before modeling.
- atomic ordering changes in Miri or libstd may affect whether the scenario is considered synchronized.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
