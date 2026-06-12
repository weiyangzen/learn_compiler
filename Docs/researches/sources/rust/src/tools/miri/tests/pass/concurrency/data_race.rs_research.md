# Research: sources/rust/src/tools/miri/tests/pass/concurrency/data_race.rs

## Purpose
This file is a self-contained Miri pass test focused on data race. Within the listed subset it contributes coverage for threading, synchronization, atomics, and Miri concurrency scheduling, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: This tests carefully crafted schedules to ensure they are not considered races. No op, blocking store removed Create the local variable, and initialize it.

## Important APIs/Data Structures
- Public or local functions exercised: `test_fence_sync`, `test_multiple_reads`, `test_rmw_no_block`, `test_simple_release`, `test_local_variable_lazy_write`, `test_read_read_race1`, `test_read_read_race2`, `mixed_size_read_read`, `convert`, `failing_rmw_is_read`.
- Local data structures: structs `EvilSend`; enums none; traits none.
- Static/constant state: statics `SYNC`, `SYNC`, `SYNC`, `P`; consts none.
- Imported APIs: `use std::sync::atomic::*`, `use std::thread::{self, spawn}`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `panic`, `thread::`, `spawn`, `Atomic`, `Ordering`, `transmute`, `ptr::`.

## Control Flow
`main` drives the test by invoking or constructing `test_fence_sync`, `test_multiple_reads`, `test_rmw_no_block`, `test_simple_release`, `test_local_variable_lazy_write`, `test_read_read_race1`, `test_read_read_race2`, `mixed_size_read_read`, `failing_rmw_is_read`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 10 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares compile flags `//@compile-flags: -Zmiri-deterministic-concurrency`; other directives `#[derive(Copy, Clone)]`.
Runtime dependencies are standard threading APIs and Miri deterministic/preemption scheduling; `std::sync::atomic` memory-ordering primitives; raw pointer, metadata, and provenance operations. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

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
