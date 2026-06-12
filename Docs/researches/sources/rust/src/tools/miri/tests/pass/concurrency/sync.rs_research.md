# Research: sources/rust/src/tools/miri/tests/pass/concurrency/sync.rs

## Purpose
This file is a self-contained Miri pass test focused on sync. Within the listed subset it contributes coverage for threading, synchronization, atomics, and Miri concurrency scheduling, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: We use `yield` to test specific interleavings, so disable automatic preemption. We are expecting to sleep for 10ms. How long of a sleep we are accepting? Even with 1000ms we still see this test fail on macOS runners.

## Important APIs/Data Structures
- Public or local functions exercised: `check_barriers`, `check_conditional_variables_notify_one`, `check_conditional_variables_timed_wait_timeout`, `check_conditional_variables_timed_wait_notimeout`, `check_mutex`, `check_rwlock_write`, `check_rwlock_read_no_deadlock`, `get_cached_val`, `expensive_computation`, `check_once`, plus 2 more.
- Local data structures: structs none; enums none; traits none.
- Static/constant state: statics `VAL`, `INIT`; consts `MAX_SLEEP_TIME_MS`.
- Imported APIs: `use std::sync::{Arc, Barrier, Condvar, Mutex, Once, RwLock}`, `use std::thread`, `use std::time::{Duration, Instant}`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `thread::`, `spawn`, `Vec`.

## Control Flow
`main` drives the test by invoking or constructing `check_mutex`, `check_rwlock_write`, `check_rwlock_read_no_deadlock`, `check_once`, `park_timeout`, `park_unpark`, `check_barriers`, `check_conditional_variables_notify_one`, `check_conditional_variables_timed_wait_timeout`, `check_conditional_variables_timed_wait_notimeout`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 12 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares revisions `//@revisions: stack tree tree_implicit_writes`; compile flags `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`; `//@compile-flags: -Zmiri-disable-isolation -Zmiri-deterministic-concurrency`.
Runtime dependencies are standard threading APIs and Miri deterministic/preemption scheduling; standard allocation, collection, or allocator interfaces. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `concurrency`, it also integrates with Miri scheduler and data-race detection behavior, so ordering assumptions in the test are part of the signal.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- the result can depend on deterministic scheduling assumptions and precise happens-before modeling.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
