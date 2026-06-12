# Research: sources/rust/src/tools/miri/tests/pass/future-self-referential.rs

## Purpose
This file is a self-contained Miri pass test focused on future polling and self-referential async state. Within the listed subset it contributes coverage for Miri pass-test coverage for Rust runtime and language semantics, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: Same thing implemented by hand Set up self-ref. Move to next state.

## Important APIs/Data Structures
- Public or local functions exercised: `new`, `poll`, `new`, `poll`, `run_fut`, `self_referential_box`, `box_poll`.
- Local data structures: structs `Delay`, `DoStuff`; enums none; traits none.
- Imported APIs: `use std::future::*`, `use std::marker::PhantomPinned`, `use std::pin::*`, `use std::ptr`, `use std::task::*`.
- Semantics touched by the code include `unsafe`, `assert`, `Box`, `Pin`, `Future`, `poll`, `ptr::`.

## Control Flow
`main` drives the test by invoking or constructing `run_fut`, `do_stuff`, `new`, `self_referential_box`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions split the scenario into 7 focused checks, keeping each assertion close to the language feature or library API being interpreted.

## Dependencies
The source declares revisions `//@revisions: stack tree tree_implicit_writes`; compile flags `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`.
Runtime dependencies are standard allocation, collection, or allocator interfaces; raw pointer, metadata, and provenance operations; pinning, futures, coroutine, or generator lowering. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
