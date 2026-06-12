# Research: sources/rust/src/tools/miri/tests/pass/concurrency/issue-miri-4655-mix-atomic-nonatomic.rs

## Purpose
This file is a self-contained Miri pass test focused on issue miri 4655 mix atomic nonatomic. Within the listed subset it contributes coverage for threading, synchronization, atomics, and Miri concurrency scheduling, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: This reproduces #4655 every single time Everything strictly less than this has been initialized by the sender. We are the only writer, so we can do non-atomic reads as well.

## Important APIs/Data Structures
- Public or local functions exercised: no helper functions beyond `main`.
- Local data structures: structs none; enums none; traits none.
- Static/constant state: statics `ARRAY`, `POS`; consts `SIZE`.
- Imported APIs: `use std::sync::atomic::{AtomicUsize, Ordering}`, `use std::{ptr, thread}`.
- Semantics touched by the code include `unsafe`, `thread::`, `spawn`, `Atomic`, `Ordering`, `repr`, `ptr::`.

## Control Flow
`main` drives the test by invoking or constructing `spawn`, `write`, `store`, `yield_now`, `read`, `load`, `join`, `unwrap`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
All behavior is expressed inline, so any failure maps directly to the file-level scenario.

## Dependencies
The source declares compile flags `//@ compile-flags: -Zmiri-fixed-schedule -Zmiri-disable-stacked-borrows`.
Runtime dependencies are standard threading APIs and Miri deterministic/preemption scheduling; `std::sync::atomic` memory-ordering primitives; Rust ABI lowering and C ABI call handling; raw pointer, metadata, and provenance operations. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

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
