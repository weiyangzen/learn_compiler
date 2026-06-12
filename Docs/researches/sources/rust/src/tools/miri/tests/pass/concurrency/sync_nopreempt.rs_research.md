# Research: sources/rust/src/tools/miri/tests/pass/concurrency/sync_nopreempt.rs

## Purpose
This file is a self-contained Miri pass test focused on sync nopreempt. Within the listed subset it contributes coverage for threading, synchronization, atomics, and Miri concurrency scheduling, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: We are making scheduler assumptions here. Spawn threads and block them on the conditional variable. Block waiting on the conditional variable.

## Important APIs/Data Structures
- Public or local functions exercised: `check_conditional_variables_notify_all`, `check_rwlock_unlock_bug1`, `check_rwlock_unlock_bug2`.
- Local data structures: structs none; enums none; traits none.
- Imported APIs: `use std::sync::{Arc, Condvar, Mutex, RwLock}`, `use std::thread`.
- Semantics touched by the code include `assert`, `assert_eq!`, `thread::`, `spawn`, `Vec`.

## Control Flow
`main` drives the test by invoking or constructing `check_conditional_variables_notify_all`, `check_rwlock_unlock_bug1`, `check_rwlock_unlock_bug2`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions isolate the interesting operation from `main`, which makes failures easier to attribute to a specific semantic case.

## Dependencies
The source declares compile flags `//@compile-flags: -Zmiri-deterministic-concurrency`.
Runtime dependencies are standard threading APIs and Miri deterministic/preemption scheduling; standard allocation, collection, or allocator interfaces. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `concurrency`, it also integrates with Miri scheduler and data-race detection behavior, so ordering assumptions in the test are part of the signal.

## Risks
- the result can depend on deterministic scheduling assumptions and precise happens-before modeling.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
