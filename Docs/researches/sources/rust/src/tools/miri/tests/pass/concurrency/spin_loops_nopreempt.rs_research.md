# Research: sources/rust/src/tools/miri/tests/pass/concurrency/spin_loops_nopreempt.rs

## Purpose
This file is a self-contained Miri pass test focused on spin loops nopreempt. Within the listed subset it contributes coverage for threading, synchronization, atomics, and Miri concurrency scheduling, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: This specifically tests behavior *without* preemption. / When a thread yields, Miri's scheduler used to pick the thread with the lowest ID / that can run. IDs are assigned in thread creation order.

## Important APIs/Data Structures
- Public or local functions exercised: `two_player_ping_pong`, `launcher`, `drop`.
- Local data structures: structs `RecvOnDrop`; enums none; traits none.
- Static/constant state: statics `FLAG`, `THREAD2_LAUNCHED`; consts none.
- Imported APIs: `use std::cell::Cell`, `use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering}`, `use std::sync::mpsc`, `use std::thread`.
- Semantics touched by the code include `thread::`, `spawn`, `Atomic`, `Ordering`, `Cell`, `Drop`.

## Control Flow
`main` drives the test by invoking or constructing `two_player_ping_pong`, `launcher`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions isolate the interesting operation from `main`, which makes failures easier to attribute to a specific semantic case.

## Dependencies
The source declares compile flags `//@compile-flags: -Zmiri-deterministic-concurrency`.
Runtime dependencies are standard threading APIs and Miri deterministic/preemption scheduling; `std::sync::atomic` memory-ordering primitives; interior mutability primitives. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `concurrency`, it also integrates with Miri scheduler and data-race detection behavior, so ordering assumptions in the test are part of the signal.

## Risks
- the result can depend on deterministic scheduling assumptions and precise happens-before modeling.
- atomic ordering changes in Miri or libstd may affect whether the scenario is considered synchronized.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
