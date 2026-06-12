# Research: sources/rust/src/tools/miri/tests/pass/concurrency/disable_data_race_detector.rs

## Purpose
This file is a self-contained Miri pass test focused on disable data race detector. Within the listed subset it contributes coverage for threading, synchronization, atomics, and Miri concurrency scheduling, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: Avoid non-determinism

## Important APIs/Data Structures
- Public or local functions exercised: no helper functions beyond `main`.
- Local data structures: structs `EvilSend`; enums none; traits none.
- Imported APIs: `use std::thread::spawn`.
- Semantics touched by the code include `unsafe`, `thread::`, `spawn`.

## Control Flow
`main` drives the test by invoking or constructing `EvilSend`, `spawn`, `race`, `join`, `unwrap`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
All behavior is expressed inline, so any failure maps directly to the file-level scenario.

## Dependencies
The source declares compile flags `//@compile-flags: -Zmiri-disable-data-race-detector`; `//@compile-flags: -Zmiri-deterministic-concurrency`; other directives `#[derive(Copy, Clone)]`.
Runtime dependencies are standard threading APIs and Miri deterministic/preemption scheduling. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `concurrency`, it also integrates with Miri scheduler and data-race detection behavior, so ordering assumptions in the test are part of the signal.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- the result can depend on deterministic scheduling assumptions and precise happens-before modeling.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
