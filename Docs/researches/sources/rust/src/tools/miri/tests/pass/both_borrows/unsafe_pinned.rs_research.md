# Research: sources/rust/src/tools/miri/tests/pass/both_borrows/unsafe_pinned.rs

## Purpose
This file is a self-contained Miri pass test focused on unsafe pinning and projection invariants. Within the listed subset it contributes coverage for borrow-model behavior under both Stacked Borrows and Tree Borrows revisions, and success means Miri can interpret the program without reporting undefined behavior or an unsupported operation. Key source notes include: Also try this with a type for which we implement `Unpin`, just to be extra mean.

## Important APIs/Data Structures
- Public or local functions exercised: `mutate`, `mut_alias`, `my_mut_alias`.
- Local data structures: structs `MyUnsafePinned`; enums none; traits none.
- Imported APIs: `use std::pin::UnsafePinned`.
- Semantics touched by the code include `unsafe`, `assert`, `assert_eq!`, `Pin`.

## Control Flow
`main` drives the test by invoking or constructing `new`, `mutate`, `get`, `read`, `mut_alias`, `my_mut_alias`. These calls build the required values, perform the unsafe or edge-case operation, and rely on assertions or successful completion as the oracle.
The helper functions isolate the interesting operation from `main`, which makes failures easier to attribute to a specific semantic case.

## Dependencies
The source declares revisions `//@revisions: stack tree tree_implicit_writes`; compile flags `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`; other directives `#![feature(unsafe_pinned)]`.
Runtime dependencies are pinning, futures, coroutine, or generator lowering. No dependency outside the listed source file is needed to understand the test logic, aside from standard-library behavior and Miri compiletest directives.

## Integration Points
The file integrates with Miri through the `tests/pass` compiletest suite: it is expected to compile, run under the interpreter, and terminate successfully. Its `//@` directives, when present, select revisions, Miri flags, target restrictions, or harness behavior for this specific source.
Because it lives under `both_borrows`, the same scenario is intended to exercise multiple borrow-tracking implementations and catch differences between Stacked Borrows and Tree Borrows.

## Risks
- the test intentionally uses unsafe or raw-pointer operations, so small interpreter-model changes can flip pass/fail behavior.
- compile flags are part of the contract; removing them can make the test cover a different semantics.

## Test/Build Signals
Primary signal: the source is in `src/tools/miri/tests/pass`, so it should build and execute successfully under the Miri test harness. Assertions inside the file provide runtime oracles; compile directives provide additional pass/fail dimensions such as revisions, flags, target constraints, or expected harness configuration.
